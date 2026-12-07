# IVMicroscopyBench

**Benchmarking AI agents on in vivo and whole-organism microscopy image analysis**

Tests whether AI agents can analyze real microscopy recordings of living tissue and whole organisms: finding the cells that die or get taken up in movies of living tissue, following cells and tissues through time-lapse movies of whole embryos and animals, screening whole embryos for structural defects, and reaching the conclusion a trained microscopist would. Each task pairs real image data with a specific analysis question, and the agent returns a structured answer that is graded deterministically. Scores show the share of attempts that reach the correct answer, counting refusals and errors as failures. A higher score means the model is more accurate at these tasks.

In this repo, there are 5 public example tasks that use the same structure and content as benchmark questions.

## License

Apache 2.0 - see [LICENSE](LICENSE).
