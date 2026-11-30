# Dunhuang mural digital restoration research workflow

[中文说明](README.md) · [Workflow](WORKFLOW.md) · [Data provenance](docs/data-provenance.md) · [Evaluation](docs/evaluation-protocol.md)

This repository provides a reproducible research workflow for AI-assisted restoration of Dunhuang mural images and other historical wall-painting images. It covers data rights, image-level provenance, mask generation, controlled training, adapter-loading checks, evaluation, expert review, and public archiving.

It contains documentation, machine-readable workflow definitions, example configurations, and blank templates. It does not contain mural images, third-party PDFs, trained weights, credentials, or a hosted restoration service.

## Scope

The workflow applies to digital image copies. AI-generated outputs may support research, education, and expert discussion. They do not establish the original appearance of an object and must not be treated as instructions for physical conservation.

General-purpose vision models may provide candidate observations about damage. They do not replace human annotation or professional diagnosis. Image metrics support comparison but do not replace expert review.

## Workflow

1. Define the research scope and preregister hypotheses, variables, metrics, and stopping rules.
2. Reproduce an interactive baseline while recording the actual inference engine and human-confirmed masks.
3. Register image sources, licenses, processing history, pairing relationships, and hashes.
4. Screen, deduplicate, and split by source group before generating synthetic training damage.
5. Generate reproducible masks and freeze human-reviewed test annotations.
6. Pin the environment and verify that adapters are loaded and active.
7. Train controlled comparisons without changing unregistered variables.
8. Run unified inference and preserve raw decoded outputs separately from presentation composites.
9. Evaluate full images, report mask-region diagnostics separately, and conduct expert review.
10. Publish only after credential, licensing, provenance, and reproducibility checks pass.

See [WORKFLOW.md](WORKFLOW.md) for the detailed procedure.

## Included resources

- [Machine-readable workflow](workflow.yaml)
- [Provenance manifest template](templates/provenance-manifest.csv)
- [Provenance JSON Schema](schemas/provenance-manifest.schema.json)
- [Experiment configuration template](templates/experiment-config.yaml)
- [Example LoRA configuration](examples/lora-sd15.example.yaml)
- [Evaluation report template](templates/evaluation-report.md)
- [Reproducibility and release checklist](docs/reproducibility.md)

## Data-source controls

The workflow supports controlled comparisons between verified original scans and explicitly registered AI-processed images. Sample size, training epochs, model configuration, and test data should remain constant. Decision rules should be registered before training. Unexecuted experiments must remain marked as planned.

## License

Original documentation, templates, workflow definitions, schemas, and example configurations are available under [CC BY 4.0](LICENSE). See [NOTICE.md](NOTICE.md) for the covered files and suggested attribution. Third-party datasets, models, software, fonts, and images remain subject to their own licenses.
