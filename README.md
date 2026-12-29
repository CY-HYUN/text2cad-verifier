# text2cad-verifier

How often does a frontier LLM write CAD code that runs, and how often does the part come out the right size?
And does one round of feedback from a verifier fix what it gets wrong?

This repo measures both on the public preview of Text2CAD-Bench, with a model writing CadQuery (Python) code
through the Anthropic Message Batches API. One-page summary: [docs/case_study.md](docs/case_study.md).
Browse every part, its program, both verdicts and a 3D view: [demo page](https://cy-hyun.github.io/text2cad-verifier/demo/).

## What is measured

Two verifiers, run on every generated program:

1. **Execution verifier** (surface check). The program runs in a separate process with a 60 s limit, imports only
   `cadquery` and `math` (an AST allow-list, checked before running), and must leave a variable `result` holding a
   solid that passes OpenCascade's `BRepCheck` with a positive volume.
2. **Size verifier** (does it match the description?). The ground-truth STEP files of the benchmark are not public,
   so the expected size comes from the text itself. The same model reads each part's overall bounding box, in mm,
   separately from the two descriptions the dataset gives for every part (`pro_prompt_en`, a step-by-step modelling
   procedure, and `geo_prompt_en`, a geometric description). A part gets an expected size only when the two
   readings agree within 2% or 0.5 mm per axis. The generated solid's bounding box is then compared with it, with
   the axes sorted, so it does not matter which axis is the long one. A block turned by 45 degrees has a larger
   box around it and counts as a mismatch, even when its size is right.

The repair round sends each failure back once, with the verifier's message: the run error, or "the bounding box is
X mm while the description implies Y mm".

## Data

`data/release.csv`: the 30% preview of [AICAD/Text2CAD-Bench](https://huggingface.co/datasets/AICAD/Text2CAD-Bench)
(CC BY 4.0), 151 prompts in three levels: L1 60, L2 61, L3 30. One id, `L2_40`, is used for two different prompts
(a notch and a groove); both are kept, the second as `L2_40_dup2`.

## Run it

```
uv sync
uv run python t2c.py selftest
uv run python t2c.py submit --style pro            # one batch, 151 programs
uv run python t2c.py spec                          # one batch, 302 size readings
uv run python t2c.py fetch <batch_id>              # repeat per batch once it has ended
uv run python t2c.py verify runs/<gen_batch> runs/<spec_batch>/spec.json
uv run python t2c.py recheck runs/<gen_batch> runs/<spec_batch>/spec.json      # the timeouts again, alone, 180 s
uv run python t2c.py repair runs/<gen_batch>       # one batch, the programs that failed a check
uv run python t2c.py fetch <repair_batch>          # once it has ended
uv run python t2c.py verify runs/<repair_batch> runs/<spec_batch>/spec.json
uv run python t2c.py recheck runs/<repair_batch> runs/<spec_batch>/spec.json
uv run python t2c.py report runs/<gen_batch> [runs/<repair_batch>]             # the first batch alone: no "after" row
```

The API key is read from `%USERPROFILE%/.anthropic/text2cad_api.env` and passed to the client only. Generated code
runs on your machine: the allow-list blocks every import except `cadquery` and `math`, and the builtins that reach
files, the OS or dynamic code. It is a filter (`safety_problem()` in `t2c.py`), not a sandbox: CadQuery itself still
writes files (`cq.exporters.export`) and leads to the OS (`cq.exporters.os`), only the run time has a limit, not the
memory, and a program written to cheat can still fake its size. Run programs from people you do not trust, whether here,
through the API below or in a copy of the Hugging Face Space (`space/app.py`), only in a container or a virtual machine
with a memory limit, no way out to the network and no credentials inside.

On a Windows 11 build with [process isolation](https://github.com/microsoft/mxc/blob/main/docs/backends/process-container/os-version-support.md)
(24H2 from 26100.9278, 25H2 from 26200.9278) and the Codex CLI installed, set `T2C_BOX` to the path of its `codex.exe` and every
program runs in that box: it can read Python and this environment, write only its own temporary folder, and reach no
network. No administrator rights are needed. Measured on 2026-12-29 on one laptop: a program that lists the home folder
passes the filter and is stopped by the box, and 12 published programs drawn at random gave the same result with and
without it. The box sets no memory limit, so programs from strangers still belong in a container.

### Serve the verifiers as an API

`serve.py` puts both checks behind HTTP (FastAPI, Pydantic validation, OpenAPI docs at `/docs`); no model is called.

```
uv run --extra serve uvicorn serve:app --port 8000
curl -X POST localhost:8000/verify -H "Content-Type: application/json" -d '{"code": "import cadquery as cq\nresult = cq.Workplane(\"XY\").box(40, 20, 10)", "expected_bbox_mm": [10, 20, 40]}'
```

`uv run --extra serve --with pytest pytest tests/test_serve.py` runs the API tests (3). The `Dockerfile` builds the same
service on `python:3.12-slim`; it has not been built on this machine.

## Results (2026-10-08, model `claude-opus-5-5`, 151 prompts per run)

Expected sizes: 132 of 151 parts got a size from both descriptions, and the two readings agreed on 120 (spec batch
`msgbatch_01JJL4qEqYR94drqWV24gQ5h`). A hand check of six agreed sizes, two per level, found all six right.

| Run | Prompt style | Batch | Programs that fail to run or give no valid solid | Size mismatches (of parts with an agreed size that ran) |
|---|---|---|---|---|
| Generation | pro | `msgbatch_01YGeeSyynmt9bEaZ4rVMQMi` | 4 | 3 of 117 |
| Same prompts again (noise) | pro | `msgbatch_01N7DeL55NxFdKBFA4uaTa3G` | 6 | 2 of 114 |
| Generation | geo | `msgbatch_017JfqoG4M6iuL9JMLdEax74` | 3 | 8 of 117 |
| After one repair round | pro | repair `msgbatch_01S9gvp5FtKNt7SGdmfywLgm` (7 sent) | 1 | 0 of 119 |
| After one repair round | geo | repair `msgbatch_01RPo71YiG8cP8mAhgQF1BfT` (11 sent) | 1 | 0 of 119 |

- **Noise.** The same 151 prompts, generated twice, differ by 2 run failures and 1 size mismatch. One repair round
  took the failures from 7 to 1 (pro) and from 11 to 1 (geo), well outside that.
- **By level.** L1 (60 simple parts) almost never fails; what fails is L2 and L3 (sweeps, lofts, patterns).
- **Most timeouts were the machine, not the model.** The first checks ran while another job held the CPU: 66 programs of
  the three generation runs timed out at 60 s. Re-run alone with a 180 s limit (`t2c.py recheck`), 64 of them finished:
  62 left a valid solid and 2 did not. The table uses the re-run results; a run that still timed out at 180 s counts as
  a failure.
- **One failure is the kernel's.** `L2_35` asks for two 20 mm bores whose axes are 10 mm apart. Cut in the order X, Y
  the solid is not valid; cut in the order Y, X it is, with the right volume. Both Opus programs were correct, and the
  table counts them as failures.
- **Cost.** 6 batches, about 0.30 M input and 0.45 M output tokens, about $5 at Batch API prices.
- **Files.** `results/<batch id>/` holds each run's generated programs, `verify.jsonl` (one row per program) and
  usage; the spec batch holds `spec.json`. `uv run python t2c.py report results/<generation> results/<repair>`
  reproduces the table without any API call.

What the repair numbers do and do not show: the size feedback told the model the expected box, so a size match
after repair is measured by the same check that guided it. It shows the model can act on the feedback, not that the
repaired part is right in every other feature. A run failure fixed after repair is a stronger signal, because the
feedback only quoted the error.

One repair shows it. `L2_1` (geo) matches its 50 x 50 x 50 box only because four loose splinters, 0.1 mm thick, stand
at the corners; the body is 33.5 x 33.5 x 50. Counted by the shape, the geo repair fixed 9 of 11 and left 1 of 119
sizes wrong.

## Limits

- The size verifier checks one thing: the overall box. `t2c.py report` therefore also lists parts in several pieces
  whose text asks for one, and a wrong number or diameter of round holes where both texts fix it (125 of 151 parts,
  `data/features.json`, read from the texts by a model). The position and depth of a hole, a step in it that no text
  asks for (a counterbore too many), slots and pockets are still not checked. The verdicts in `results/` are older than
  the hole measurement, so `report` prints "round holes not measured" for them; `verify` run again on a copy of the
  batch folder adds it.
- The expected size is a model's reading of the text, not a measurement. Agreement between two separately written
  descriptions makes a misreading less likely, not impossible. A hand check of six agreed sizes, two per level,
  found all six right (seed 20261008).
- One repeat run per style and generator measures the noise, for Opus 5.5 and Sonnet 5.5 (see the
  [case study appendix](docs/case_study.md#appendix-2026-10-10-other-generators-a-geo-repeat-and-the-encoding-fix)).
- No ground-truth geometry: the benchmark's STEP files are not public, so neither IoU nor Chamfer distance is reported.
- A run that timed out depends on the machine; the 180 s re-run is this repo's rule, not the benchmark's.
