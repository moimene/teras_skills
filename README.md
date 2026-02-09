# teras_skills

Repositorio de skills para agentes / chatbots usados en Teras.

## Contenido actual
- `presentaciones-ejecutivas-inmobiliario/`: Skill estilo Bolivia para crear teasers ejecutivos de oportunidades inmobiliarias (PPTX + outline ES/EN + scripts de gráficos).

## Uso rápido
```bash
git clone https://github.com/moimene/teras_skills.git
cd teras_skills/presentaciones-ejecutivas-inmobiliario
python3 scripts/build_template.py          # genera assets/teaser-template.pptx
python3 scripts/generate_charts.py         # genera assets/charts/*.png
```
Sigue las instrucciones del README dentro de cada skill para agentes (Codex, Claude Code, etc.) o chatbots estándar (ChatGPT, Gemini).

## Estructura sugerida
Cada skill incluye:
- `SKILL.md` + `agents/openai.yaml`
- `references/` para outline/checklists
- `assets/` para plantillas y gráficos
- `scripts/` para utilidades reproducibles
