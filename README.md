# Claude Code Offline

**Technical Research — Mayo 2026 · Creai Tech**

> ¿Hasta dónde llega Claude Code sin internet?

---

## Objetivo

Explorar el uso de Claude Code en escenarios sin conexión (o con conectividad restringida): qué funciona, qué se rompe, qué alternativas existen para sustituir el modelo remoto con uno local, y cuándo vale la pena el trade-off.

## Preguntas a responder

1. **¿Qué partes de Claude Code requieren red obligatoriamente?** API a Anthropic, MCP servers remotos, herramientas como `WebFetch` / `WebSearch`, telemetría, instalación de skills.
2. **¿Existe una ruta soportada para usar modelos locales?** (Ollama, llama.cpp, LM Studio, vLLM) — vía proxy compatible con API de Anthropic, o vía un fork / configuración.
3. **¿Qué calidad se pierde?** Comparar tareas reales (refactor, debugging, multi-archivo) con Opus/Sonnet vs un modelo local de tamaño razonable.
4. **¿Qué workflow sí sobrevive offline?** Edición local, lectura de archivos, ejecución de bash, hooks, skills locales, MCP servers locales.
5. **¿Cuándo tiene sentido?** Entornos air-gapped, datos sensibles que no pueden salir, viajes sin red estable, costos.

## Escenarios a probar

- [ ] Claude Code con la red completamente apagada — ¿qué falla?
- [ ] Apuntar Claude Code a un endpoint local compatible (proxy → Ollama / LM Studio)
- [ ] Modelos candidatos para tareas de código: `qwen2.5-coder`, `deepseek-coder`, `llama-3.1`, otros
- [ ] Tareas benchmark: arreglar un bug en este repo, agregar un endpoint, refactor con multi-edit
- [ ] MCP local (filesystem, git) vs MCP remoto — qué se queda y qué se va

## Entregable

- Documento con hallazgos (qué funcionó, qué no, cómo configurarlo)
- Script o config de ejemplo para reproducir el setup offline
- Tabla comparativa: tarea × modelo × resultado
- Recomendación final: ¿vale la pena? ¿en qué casos?

## Estructura sugerida

```
mayo-2026-claude-code-offline/
├── README.md             # Este archivo
├── notes/                # Hallazgos por experimento
├── configs/              # settings.json, proxies, scripts
└── benchmarks/           # Tareas de prueba + resultados
```

## Estado

🟡 **En kickoff** — definiendo alcance y escenarios.
