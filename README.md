# Computação Gráfica — CCB0941 (IFC Blumenau)

Código e *scaffolds* da disciplina **CCB0941 — Computação Gráfica**
(Bacharelado em Ciência da Computação, IFC Blumenau), **edição 2026.2**.
Docente: Paulo C. Rodacki Gomes.

Um diretório por aula em `aulas/`, publicado **incrementalmente** ao longo do
semestre. Cada *scaffold* é um programa curto e comentado, feito para você
**ler de cima a baixo, prever o resultado, rodar e modificar** — não é um pacote
a instalar. A avaliação mira o *entendimento do resultado* (prever, depurar,
explicar, criticar), não a produção de código; o uso de LLM é permitido e deve
ser declarado.

## Aulas disponíveis

- **`aulas/aula01/`** — M1: primeira janela interativa em `pyglet` (primitivas,
  loop de eventos). Inclui um apêndice opcional de OpenGL "cru" (`moderngl`).

## Como rodar

```bash
cd aulas/aula01
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python primeira_janela.py
```

Cada pasta de aula tem seu próprio `README.md` e `requirements.txt`.

## Licença

Código sob licença MIT (ver `LICENSE`).
