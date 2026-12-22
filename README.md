# Hi, I'm Andrés 👋

Software engineer from Ciudad Victoria, Mexico. I build full-stack and AI apps with React, Node.js, Python and Supabase, and I run local LLMs on a 2018 laptop with a 4 GB GPU.

💼 Available for freelance work: [see my projects](https://www.elmyutant.dev/work) or [email me](mailto:andrespalomor@outlook.com)

🗣️ Español nativo · English C1

## Open source

- **[Magnitude](https://github.com/magnitudedev/magnitude)** (local LLM inference engine)
  - Merged: [docs for AMD GPUs on Linux](https://github.com/magnitudedev/magnitude/pull/652) (RADV check, nonfinite and device-lost troubleshooting)
  - Reported 3 Vulkan bugs on a 4 GB AMD GPU ([#395](https://github.com/magnitudedev/magnitude/issues/395), [#396](https://github.com/magnitudedev/magnitude/issues/396), [#527](https://github.com/magnitudedev/magnitude/issues/527)) with minimal repros. All three were fixed in releases, and I retested each one.
- **[Ollama](https://github.com/ollama/ollama)** (local LLM runtime)
  - [#20114](https://github.com/ollama/ollama/issues/20114): the fixed 1 GiB VRAM reserve pushes 7B models to CPU on 4 GB GPUs. Tested the proposed fix ([#20116](https://github.com/ollama/ollama/pull/20116)): +18–55% tok/s.
  - Posted Vulkan test results for the `ollama ps` memory fix ([#19324](https://github.com/ollama/ollama/pull/19324)).

## Projects

| Project | What it is | Stack |
|---|---|---|
| [agua-victoria](https://github.com/PalomoAn/agua-victoria) ([live](https://palomoan.github.io/agua-victoria/)) | Tells people in Ciudad Victoria when their water is scheduled to come on, by colonia. Scrapes the city's rationing calendar every morning | Python, Playwright, D3, GitHub Actions |
| [low-vram-llm-bench](https://github.com/PalomoAn/low-vram-llm-bench) | Benchmarks Ollama, Magnitude and llama.cpp on a 4 GB GPU: speed, stability, 16 sandboxed coding tasks, and a community leaderboard built by CI | Python, Vulkan, GitHub Actions |
| [systemd-rewind](https://github.com/PalomoAn/systemd-rewind) | A Wrapped-style year in review for any systemd machine. Read-only, no root, redacts personal details | Python (stdlib) |
| [elmyutant](https://github.com/PalomoAn/elmyutant) | My site as an "OS in the browser": illustration gallery, Letterboxd film shelf, blog | Next.js, Supabase |

## Stack

- **Languages:** Python, JavaScript/TypeScript, SQL
- **Web:** React, Next.js, Node.js, Express, Supabase (PostgreSQL), D3
- **Data & ML:** pandas, scikit-learn, statsmodels
- **Infra:** Linux (Fedora), Docker, GitHub Actions, Ollama, llama.cpp, Playwright

## Elsewhere

🌐 [elmyutant.dev](https://www.elmyutant.dev) · 🎬 [Letterboxd](https://letterboxd.com/elMyutant/)
