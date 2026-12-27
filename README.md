# 🎥 Creación de Videos 2D — Pipeline de Animación & Locución Neuronal

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://python.org)
[![TTS](https://img.shields.io/badge/Kokoro%20TTS-ONNX%20v1.0-FF6C37)]()
[![Remotion](https://img.shields.io/badge/Animation-Canvas2D%20%7C%20Remotion-0B84F3)]()

Pipeline automatizado para la producción de videos animados 2D con **locución neuronal en español neutro/latino**, sincronización palabra por palabra y diseño modular reutilizable.

---

## 📁 Estructura del Proyecto

```text
├── skills/
│   ├── 2d-animation-studio/
│   │   └── SKILL.md          # Pipeline de 5 etapas para animación 2D modular
│   └── kokoro-latam-voices/
│       └── SKILL.md          # Catálogo de voces calibradas y mezclas en español latino
├── tts_generator.py          # Script en Python para síntesis de voz con Kokoro TTS ONNX
└── README.md
```

---

## 🎙️ Voces Calibradas (`tts_generator.py`)

Basado en **Kokoro TTS ONNX v1.0**:
- `alex_adam` — voz masculina grave para narración cinematográfica.
- `dora_sara_romance` — voz femenina melódica y cálida.
- `alex_puro` — voz masculina directa y técnica.
- `santa_puro` — voz expresiva para personajes animados y cómicos.

### Requisitos de Python

```bash
pip install kokoro-onnx soundfile numpy
```

---

## 🎬 Etapas del Pipeline 2D

1. **Guion estructurado** (`script.json`)
2. **Timing a nivel de palabra** para sincronización exacta audio-visual
3. **Modelado y rigging de personajes 2D** en Canvas2D / Remotion
4. **Mezcla de audio y efectos de sonido (SFX)**
5. **Control de calidad visual y rítmico**

---

## 👤 Autor

**Martín Pestana** — *CRM, MarTech & AI Automation Specialist*  
[LinkedIn](https://www.linkedin.com/in/martinpestanar) · [GitHub](https://github.com/martinpestanar) · [Email](mailto:martinenrique.pe@gmail.com)
