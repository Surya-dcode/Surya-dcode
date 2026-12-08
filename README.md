### Hi, I'm Surya

I build AI that people use every day. For the past year that's been a floor-plan design platform at Dream Forge, a design-tech startup: computer vision that turns hand-drawn plans into editable drawings, LLM tools that show where every answer came from, a 3D view of the house on its real lot, and the Azure services it all runs on. It has handled 400+ floor plans so far.

I can't share that code, so I've rebuilt some of the same ideas from scratch as small open-source projects, using made-up data. Each one takes on a single problem and walks through how I solved it, with tests and measurements to back it up.

**Portfolio:** [surya-dcode.github.io](https://surya-dcode.github.io) · **Looking for:** AI engineer, ML engineer and forward deployed engineer roles, happy to relocate

#### AI engineering: LLMs, retrieval and evals
- [cited-extract](https://github.com/Surya-dcode/cited-extract): facts out of any PDF with the exact quote and page for each one, checked
- [rag-audit](https://github.com/Surya-dcode/rag-audit): find which stage of a RAG system fails, from chunking to retrieval to grounding
- [llm-stream-guard](https://github.com/Surya-dcode/llm-stream-guard): stream LLM output without ever saving an error message as the answer
- [llm-eval-harness](https://github.com/Surya-dcode/llm-eval-harness): compare models on your own task, with latency and cost
- [whisper-brief](https://github.com/Surya-dcode/whisper-brief): audio in, a schema-checked brief out

#### ML engineering: models in production
- [segformer-to-prod](https://github.com/Surya-dcode/segformer-to-prod): fine-tune a segmentation model, quantize it, and serve it without restart loops
- [lazy-model-server](https://github.com/Surya-dcode/lazy-model-server): load models on first use, evict them to stay under a memory budget

#### Forward deployed: customer data and integrations
- [partner-api-kit](https://github.com/Surya-dcode/partner-api-kit): give a partner your data through keys, signed webhooks and a contract that can't drift
- [sheet-mapper](https://github.com/Surya-dcode/sheet-mapper): map a customer's messy spreadsheets onto your schema, with evidence and a human check
- [site-hazard-lookup](https://github.com/Surya-dcode/site-hazard-lookup): seismic, soil and flood data for a US address, with the source of every value
- [dual-validators](https://github.com/Surya-dcode/dual-validators): a Python and a JavaScript validator kept in exact agreement

#### Reliability and performance
- [resilient-jobs](https://github.com/Surya-dcode/resilient-jobs): a SQLite job queue whose jobs survive worker crashes
- [payload-diet](https://github.com/Surya-dcode/payload-diet): big JSON APIs that stay fast on slow links
- [calm-autosave](https://github.com/Surya-dcode/calm-autosave): autosave that never lands mid-stroke and re-encodes only what changed
- [resumable-recorder](https://github.com/Surya-dcode/resumable-recorder): browser recording that never loses a take

#### 3D, CAD and graphics
- [render-glitch-lab](https://github.com/Surya-dcode/render-glitch-lab): one NaN pixel blacks out a frame through bloom; three render bugs, reproduced and fixed
- [glb-doctor](https://github.com/Surya-dcode/glb-doctor): find and fix broken GLB models, then shrink them for the web
- [plan-to-dxf](https://github.com/Surya-dcode/plan-to-dxf): floor plan JSON to a DXF an architect can keep working on
- [smooth-ink](https://github.com/Surya-dcode/smooth-ink): pen and finger ink for the web at 60 fps, without dropped strokes

#### Optimization
- [fair-shift-scheduler](https://github.com/Surya-dcode/fair-shift-scheduler): fair weekly shift schedules with OR-Tools CP-SAT

Python · PyTorch · ONNX Runtime · OpenCV · FastAPI · Flask · React · Next.js · Three.js · Azure · Docker · GitHub Actions
