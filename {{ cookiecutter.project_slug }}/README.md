# {{ cookiecutter.project_name }}

Author: {{ cookiecutter.author_name }}

This project was generated using the **Research Cookiecutter Template**.  
It provides a coherent layout for multi-language scientific work
(Python, C++, Mathematica, Lean, LaTeX), supporting three growth tiers:

- **Seed** – minimal, idea exploration  
- **Growing** – research-ready  
- **Full** – publication-level, multi-language, reproducible

## 📁 Structure (auto-generated)

- `definitions/` — model equations, parameters, shared constants  
- `notebooks/` — exploratory analysis and prototyping  
- `src/` — core Python/C++/Mathematica/Lean modules  
- `docs/` — LaTeX draft or full paper (depending on tier)  
- `experiments/` — configs + results for reproducible experiments  
- `tests/` — unit tests (Full tier)  
- `scripts/` — automation helpers  
- `project-guidelines.md` — naming, workflow, conventions  

## ⚙️ How to begin

1. Read `project-guidelines.md`  
2. Open `notebooks/exploration.ipynb` and start prototyping  
3. Move stable code into `src/python/{{ cookiecutter.module_name }}/`  
4. Add Lean/C++/Mathematica components if selected  
5. Document results in `docs/`  
## 🧪 Running tests

```bash
pytest tests/python
```  
## Start project
Run `python -m cookiecutter .\cookiecutter-research-template\`
