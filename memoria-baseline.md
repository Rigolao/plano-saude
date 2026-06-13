---
name: health-baseline-junho-2026
description: Linha de base de saúde do Matheus (jun/2026) e plano de treino acordado — comparar no próximo export do Apple Health (~jul/ago 2026)
metadata: 
  node_type: memory
  type: project
  originSessionId: 5f42f755-295c-484d-bcc4-a2b03e91fba5
---

Baseline 2026-06-12 (export Apple Health analisado em `health_summary.json` / `health_analysis.json` na pasta do projeto):
- VO2max 41,9 · FC repouso 60 (era 66 há 6 meses) · HRV 73 ms · sono médio 6h32, só 37% das noites ≥7h · peso ~83 kg (sem pesagem desde set/2025) · 26 anos, 1,77 m.
- Histórico: colapso de treino dez/2025–fev/2026 (fev = 0 treinos), recuperação desde abril.

Plano acordado (v3, ver últimos widgets da sessão):
- Musculação: seg posterior 17h (home office, acorda ~7h, trabalho 8–17h, treina após), qua peito/ombro/tríceps 6h30, qui quadríceps 6h30, sex costas/bíceps 6h30. 2 séries válidas, teto 12 reps → sobe carga. Abdutora trocou adutora na quinta; core 2×/sem novo.
- Cardio VO2max: seg 18h pós-musculação (zona 2 FC 117–136) + ter 11h30 (zona 2; semana 5+ = 4×4 a FC 175–184). Beach tennis qua/qui/sex 11h (lazer, não cortar). Mestrado sex 14–22h30 + sáb 8–12, quinzenal; grade muda por semestre.
- Plano exportado: `plano_semanal_saude.html` / `.pdf` na pasta do projeto — regenerar PDF via Chrome headless após editar HTML.
- Sono: áudio sem tela + sleep timer 25 min, luz 22h15 (ansiedade no silêncio — usa YouTube pra dormir; nunca sugerir "celular fora do quarto" seco). Terça acorda 7h (psicólogo 8h30; compensa violino de segunda até 22h).
- Metas Watch: exercício 50→75 min já; movimento 800→900 após 4 semanas sustentadas.

**Why:** usuário vai exportar dados de novo em 4–6 semanas pra comparar antes/depois.
**How to apply:** no próximo export, rodar `parse_health.py` + `analyze_health.py` (já na pasta) e comparar com estes números. Grade do mestrado muda a cada semestre → reencaixar quadro quando ele mandar horários novos.
