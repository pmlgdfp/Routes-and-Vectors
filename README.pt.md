# Routes and Vectors

Rota com horas, vetores e diretos no mapa.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest) · [Manual em PDF](manual/Routes-and-Vectors-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Routes-and-Vectors/total?label=downloads)

![Routes and Vectors](images/route.png)

## Instalar e usar, em resumo

1. Descarrega [`Routes-and-Vectors-Quick.exe`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. Clica no tipo de avião (por exemplo `A320`) na etiqueta.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Routes and Vectors** desenha a rota do voo com a hora em cada ponto e deixa dar proas e diretos com o rato.

### Para que serve

- Ver a que horas o voo passa em cada ponto.
- Dar uma proa ou um direto sem escrever.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Routes-and-Vectors-Quick.exe`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Routes-and-Vectors-Setup.exe`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Routes-and-Vectors.zip`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Routes-and-Vectors.dll`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Routes-and-Vectors-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Routes and Vectors** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Routes-and-Vectors-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Routes-and-Vectors-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Routes-and-Vectors.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Routes-and-Vectors.dll**.
3. Clica em **Routes and Vectors** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Routes-and-Vectors-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Routes-and-Vectors-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Routes and Vectors**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### A rota com as horas

![A rota com as horas](images/route-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Clica no tipo de avião para mostrar a rota. |
| **2** | Hora prevista (UTC) em cada ponto, a verde. |

### Um vetor a ser dado

![Um vetor a ser dado](images/vector-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Bolinha do avião: carrega e puxa. |
| **2** | Proa e distância até ao rato. |
| **3** | A tracejado, o ponto da rota a que vai ligar. |

## Passo a passo

### Ver a rota

1. Clica no tipo de avião (por exemplo `A320`) na etiqueta.
2. Clica outra vez para a tirar.

### Dar uma proa

1. Carrega na bolinha do avião, puxa e larga onde queres.
2. Diz a proa ao piloto. A rota passa a contar com ela.
3. <kbd>Esc</kbd> ou o botão direito desiste.

### Dar um direto

1. Puxa até ao ponto da rota. Aparece o nome dele.
2. Larga em cima do ponto. Com <kbd>Alt</kbd> carregado dá sempre proa.

> [!NOTE]
> Os vetores só funcionam nos voos que assumiste. Com uma proa dada, a etiqueta mostra um quadrado pequeno no lugar do ponto seguinte (projeto **Radar-Labels**).

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Routes-and-Vectors/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Routes-and-Vectors
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
