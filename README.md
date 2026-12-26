# Computação Gráfica — CCB0941 (IFC Blumenau)

Código e *scaffolds* da disciplina **CCB0941 — Computação Gráfica**
(Bacharelado em Ciência da Computação, IFC Blumenau), **edição 2026.2**.
Docente: Paulo C. Rodacki Gomes.

> **Oferta 2026/2 concluída.** O repositório fica publicado para consulta e não
> recebe mais atualizações.

Um diretório por aula em `aulas/`, publicado ao longo do semestre. Cada *scaffold* é um programa curto e comentado, feito para você
**ler de cima a baixo, prever o resultado, rodar e modificar** — não é um pacote
a instalar. A avaliação mira o *entendimento do resultado* (prever, depurar,
explicar, criticar), não a produção de código; o uso de LLM é permitido e deve
ser declarado.

## Aulas disponíveis

- **`aulas/aula01/`** — M1: primeira janela interativa em `pyglet` (primitivas,
  loop de eventos). Inclui um apêndice opcional de OpenGL "cru" (`moderngl`).
- **`aulas/aula02/`** — M2: **scaffold inicial** do Color Picker (a completar):
  esqueleto em `pyglet`; você implementa sliders R/G/B, cor aditiva e reset.
- **`aulas/aula03/`** — M3 (1/3): **scaffold inicial** do editor 2D (a completar):
  translação pronta; você implementa rotação, escala e composição de
  transformações em coordenadas homogêneas.
- **`aulas/aula04/`** — M3 (2/3): **scaffold** de window ↔ viewport, com zoom,
  pan e *picking* pela matriz inversa.
- **`aulas/aula05/`** — OpenGL moderno "puro" (`glfw` + `PyOpenGL`): três
  exemplos para ler, prever, rodar e modificar (VBO, VAO, EBO e *shaders*). Usa o
  `requirements.txt` da própria pasta.

## Como rodar (e onde fazer o seu trabalho)

Faça o seu trabalho numa **cópia** do scaffold, dentro de `solucoes/` — uma pasta
que o git **ignora**. Assim, atualizar o repositório nunca sobrescreve o que você
já fez.

```bash
git clone https://github.com/rodacki/cg-ifc-2026-2.git
cd cg-ifc-2026-2
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install pyglet

# copie o scaffold da aula para a SUA pasta e edite a copia:
cp aulas/aula02/color_picker.py solucoes/color_picker.py
python solucoes/color_picker.py
```

Cada pasta de aula tem seu próprio `README.md` e `requirements.txt`.

## Como atualizar (sem perder o seu trabalho)

Para baixar as aulas novas, **nunca clone de novo** — use `git pull` de dentro da
pasta do repositório:

```bash
cd cg-ifc-2026-2
git pull
```

Como o seu trabalho fica em `solucoes/` (ignorada pelo git), o `git pull` só
*acrescenta* o conteúdo novo e **não toca** nos seus arquivos.

**Se você editou um scaffold no lugar** (por exemplo, mexeu direto em
`aulas/aula01/primeira_janela.py`) e o `git pull` reclamar de conflito, o seu
trabalho **não se perde**. Guarde-o, atualize e recupere:

```bash
git stash        # guarda as suas edicoes num "bolso"
git pull         # baixa o conteudo novo
git stash pop    # devolve as suas edicoes por cima
```

(Inseguro com git? A alternativa à prova de bala é copiar a pasta inteira antes de
atualizar: `cp -r cg-ifc-2026-2 backup-cg`.)

## Licença

Código sob licença MIT (ver `LICENSE`).
