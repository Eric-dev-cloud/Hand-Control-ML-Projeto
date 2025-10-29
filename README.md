# 🖱️ ML Hand Control

Projeto para controle de cursor a partir de movimentos da mão usando visão computacional e, opcionalmente, aprendizado por reforço. O repositório contém a estrutura de diretórios e um ponto de entrada mínimo em `src/train.py` para evolução incremental.

## 🧭 Descrição Geral
O objetivo é mapear informações visuais da mão (landmarks capturados pela câmera) para comandos de cursor. O desenvolvimento está organizado em duas frentes complementares:
- Baseline de RL em ambiente discreto (GridWorld), utilizado para estudar conceitos de exploração/aproveitamento, função de recompensa e atualização de política/valores.
- Extensão com visão computacional para controle real do cursor, utilizando landmarks de mão para produzir ações discretas (mover nas direções cardeais/diagonais) e eventos de clique.

Decisões de projeto típicas incluem: normalização de coordenadas, filtragem de ruído, definição de zona morta, taxa de atualização do cursor e desenho da função de recompensa (caso RL). O repositório, no estado atual, é um esqueleto preparado para receber essas implementações.

## 🗂️ Estrutura
```
.
├── src/
│   ├── envs/              # ambientes/MDPs (ex.: GridWorld) [a implementar]
│   ├── agents/            # agentes RL (ex.: QLearning) [a implementar]
│   ├── utils/             # métricas, plots, seed, helpers [a implementar]
│   └── train.py           # placeholder (ponto de entrada)
├── experiments/
│   ├── configs/           # hiperparâmetros (YAML/JSON) [a implementar]
│   └── runs/              # logs, checkpoints, métricas [a implementar]
├── results/               # figuras/tabelas finais (gráficos)
└── README.md
```

## 🧩 Componentes Planejados
- Captura de vídeo e deteção de mão (MediaPipe Hands).
- Normalização de landmarks para o referencial da tela.
- Mapeamento gesto→ação (ex.: pinça = clique; deslocamento = mover).
- Política de controle com exploração (ε-greedy) e decaimento de ε quando aplicável.
- Métricas e visualizações: curvas de recompensa/sucesso, evolução de ε, e heatmap de Q-Table (no caso RL tabular).

## 📐 Fórmulas (Q-Learning)
- Atualização Q:
  [ Q(s,a) ← Q(s,a) + α ( r + γ max_{a'} Q(s',a') − Q(s,a) ) ]
- Política ε-greedy: com prob. ε → ação aleatória; com prob. 1−ε → argmax_a Q(s,a)
- Decaimento: ε_t = max(ε_min, ε_0 · d^t)

## ▶️ Uso (à medida que implementar)
1) Ambiente virtual e dependências (exemplo):
```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Linux/macOS
pip install -r requirements.txt  # criar quando definir as libs
```
2) Execução do placeholder:
```bash
python -m src.train
```
3) Após implementar treino/avaliação, exportar gráficos em `results/` e registrar decisões de projeto (recompensas, hiperparâmetros, filtros, etc.).

## 🛣️ Roadmap Sugerido
- Implementar baseline RL (QLearning + GridWorld) com registro de métricas e gráficos.
- Integrar MediaPipe Hands para extração de landmarks e normalização.
- Definir mapeamento de gestos para ações de cursor e validação em testes locais.
- Ajustar função de recompensa/hiperparâmetros; comparar variações (ablação) e consolidar resultados.

---
Foco: documentação clara das decisões, reprodutibilidade e visualização dos resultados.


Autor: Eric Edson Lopes Torres — Matrícula: 01758326
