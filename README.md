### Hi, I'm Surya

I build AI tools that people use every day. For the past year I've been working on a floor-plan design platform at Dream Forge, a design-tech startup. My work there covers computer vision that turns hand-drawn plans into editable drawings, LLM tools that show where every answer came from, a 3D view of the house on its real lot, and the Azure services behind all of it. More than 400 floor plans have gone through the platform so far.

I also build small open-source projects around problems I find interesting, all running on sample data. Each one takes on a single problem and walks through how I solved it, with tests and measurements to back it up.

**Portfolio:** [surya-dcode.github.io](https://surya-dcode.github.io) · **Looking for:** AI engineer, ML engineer and forward deployed engineer roles. Open to relocating.

#### AI engineering: LLMs, retrieval and evals
- [cited-extract](https://github.com/Surya-dcode/cited-extract): pull facts out of any PDF, each one checked against the exact quote and page it came from
- [rag-audit](https://github.com/Surya-dcode/rag-audit): find out which stage of a RAG system is failing, from chunking to retrieval to grounding
- [llm-stream-guard](https://github.com/Surya-dcode/llm-stream-guard): stream LLM output without ever saving an error message as the answer
- [llm-eval-harness](https://github.com/Surya-dcode/llm-eval-harness): compare LLMs on your own task, including latency and cost
- [whisper-brief](https://github.com/Surya-dcode/whisper-brief): turn an audio recording into a structured brief that is checked against a schema

#### ML engineering: models in production
- [segformer-to-prod](https://github.com/Surya-dcode/segformer-to-prod): fine-tune a segmentation model, quantize it, and serve it without restart loops
- [lazy-model-server](https://github.com/Surya-dcode/lazy-model-server): load models the first time they're needed and evict them to stay under a memory budget

#### Forward deployed: customer data and integrations
- [partner-api-kit](https://github.com/Surya-dcode/partner-api-kit): share data with a partner through API keys, signed webhooks and a contract that can't drift
- [sheet-mapper](https://github.com/Surya-dcode/sheet-mapper): map a customer's messy spreadsheets onto your schema, with evidence for each match and a human review step
- [site-hazard-lookup](https://github.com/Surya-dcode/site-hazard-lookup): look up seismic, soil and flood data for any US address, with the source of every value
- [dual-validators](https://github.com/Surya-dcode/dual-validators): keep a Python validator and a JavaScript validator in exact agreement

#### Reliability and performance
- [resilient-jobs](https://github.com/Surya-dcode/resilient-jobs): run a SQLite job queue whose jobs survive worker crashes
- [payload-diet](https://github.com/Surya-dcode/payload-diet): keep large JSON responses fast on slow connections
- [calm-autosave](https://github.com/Surya-dcode/calm-autosave): autosave that never interrupts a stroke and re-encodes only what changed
- [resumable-recorder](https://github.com/Surya-dcode/resumable-recorder): record audio in the browser without ever losing a take

#### 3D, CAD and graphics
- [render-glitch-lab](https://github.com/Surya-dcode/render-glitch-lab): reproduce and fix three WebGL rendering bugs, including a single NaN pixel that blacks out the whole frame through bloom
- [glb-doctor](https://github.com/Surya-dcode/glb-doctor): find and fix broken GLB models, then shrink them for the web
- [plan-to-dxf](https://github.com/Surya-dcode/plan-to-dxf): turn floor plan JSON into a DXF file an architect can keep editing
- [smooth-ink](https://github.com/Surya-dcode/smooth-ink): draw with a pen or finger in the browser at 60 fps without dropping strokes

#### Optimization
- [fair-shift-scheduler](https://github.com/Surya-dcode/fair-shift-scheduler): build fair weekly shift schedules with OR-Tools CP-SAT

Python · PyTorch · ONNX Runtime · OpenCV · FastAPI · Flask · React · Next.js · Three.js · Azure · Docker · GitHub Actions
