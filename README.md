# Cálculo numérico

Repositório de materiais de aula, atividades e resoluções de Cálculo Numérico,
com implementações em Python organizadas em cadernos Jupyter (`.ipynb`).

## Estrutura do repositório

```text
calculo-numerico/
├── atividades/                  # Materiais de aula, enunciados e cadernos de apoio
│   ├── Aula_*.ipynb
│   ├── Sistemas_Lineares_Gauss_LU.ipynb
│   ├── Tarefa_Interpolacao_Erros.ipynb
│   └── ...
├── resoluções/                  # Resoluções das atividades e recursos visuais
│   ├── Atividade03.ipynb
│   ├── CN_Atividade*.ipynb
│   ├── Resolucao_Tarefa_Interpolacao_Erros.ipynb
│   ├── PNG_Atividade_1.png
│   ├── GIF_Atividade_1.gif
│   └── eliminacao_gauss_3d_equacoes.gif
├── stencil_calculo_numerico.txt # Guia rápido de Python e bibliotecas numéricas
├── poesia matematica.md        # Poema de Álvaro de Campos sobre o binómio de Newton
├── requirements.txt            # Dependências Python do projeto
├── .gitignore                  # Arquivos e pastas ignorados pelo Git
└── README.md                   # Apresentação e instruções de uso
```

- **[atividades/](atividades/):** reúne os enunciados e materiais de estudo sobre
  representação numérica, erros, raízes de funções, sistemas lineares,
  interpolação e integração numérica. Os cadernos podem incluir exemplos e
  código-base para completar.
- **[resoluções/](resoluções/):** reúne as soluções das atividades, com código,
  análises e resultados. Os arquivos PNG e GIF acompanham as resoluções com
  gráficos e animações.
- **[stencil_calculo_numerico.txt](stencil_calculo_numerico.txt):** referência
  rápida de sintaxe Python e funções de bibliotecas usadas em cálculo numérico.
- **[poesia matematica.md](poesia%20matematica.md):** poema de Álvaro de Campos,
  heterônimo de Fernando Pessoa, que aproxima a beleza do binómio de Newton
  à da Vénus de Milo, com referência bibliográfica e link para a fonte.
- **[requirements.txt](requirements.txt):** lista as bibliotecas necessárias
  para trabalhar com os cadernos.

Por exemplo, o enunciado de erros de interpolação está em
[Tarefa_Interpolacao_Erros.ipynb](atividades/Tarefa_Interpolacao_Erros.ipynb),
e sua resolução está em
[Resolucao_Tarefa_Interpolacao_Erros.ipynb](resoluções/Resolucao_Tarefa_Interpolacao_Erros.ipynb).

## Ambiente Python

No PowerShell, a partir da pasta do projeto:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

No VS Code, com as extensões Python e Jupyter instaladas, abra um caderno de
`atividades/` ou `resoluções/` e selecione `.venv\Scripts\python.exe` como
ambiente Python do kernel. Execute as células na ordem em que aparecem ou use
**Executar Tudo**, e salve o caderno para manter os resultados.

As pastas `.venv/`, `__pycache__/` e `.ipynb_checkpoints/` são locais e estão
listadas no `.gitignore`; elas não fazem parte do material versionado.
