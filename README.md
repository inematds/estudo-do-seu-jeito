# estudo-do-seu-jeito

[![Estudo do seu jeito](guia/assets/banner.jpg)](https://inematds.github.io/estudo-do-seu-jeito/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**Ensine o seu filho (ou o seu aluno) do jeito que ele aprende, mesmo sem dominar a matéria.**

## O que é

Quando o filho (ou o aluno) começa a ir mal, quem quer ajudar costuma não saber a matéria nem o jeito certo de explicar.
**Estudo do seu jeito** é um kit grátis com uma fórmula de 8 passos. A IA ensina você primeiro e depois monta um guia de estudo
no jeito do aluno, com esquemas, exemplos da vida real e questões tiradas só do material da aula. Também ajuda a
testar, sem esconder nada, qual jeito de estudar funciona para ele. Para usar, basta um chat de IA. Para ir além, use o
Claude Code ou o Codex.

📖 Guia (landing + passo a passo): **https://inematds.github.io/estudo-do-seu-jeito/guia/** ·
🎬 Vídeo: https://www.youtube.com/watch?v=-o7ZVYKurNg
🧪 Exemplo do app do aluno: **https://inematds.github.io/estudo-do-seu-jeito/guia/demo/** (também em inglês: `guia/demo/en/`, e espanhol: `guia/demo/es/`)

## Como começar (cole na sua IA)

```text
Leia o kit "Estudo do seu jeito" em https://github.com/inematds/estudo-do-seu-jeito (o README explica a fórmula de 8 passos e os pedidos prontos).
Quero montar um guia de estudo para [quem], que está em [matéria e nível]. Vou anexar o material: anotações, guia do professor, a última prova.
1. Ainda não construa nada. Primeiro me pergunte o que você precisa saber: como o professor avalia, como [quem] aprende, o que errou.
2. Me dê 2 ou 3 opções de como organizar o guia, com o lado bom e o ruim de cada uma.
3. Regra fixa: todo conteúdo e toda questão saem só do material que eu mandar, com a frase que prova a resposta. Se faltar, me pergunte.
4. Quando eu escolher, me mostre um resumo do plano e espere o meu sim.
```

## A história que deu origem à fórmula

Lúcia é mãe de quatro filhos e tem há 21 anos uma agência de marketing com o marido, dentro de casa. A filha mais
velha, Clara, foi estudar biologia marinha numa faculdade a cinco horas de casa. Clara, que só tirava nota máxima,
começou a ir mal numa matéria de que gostava: muito conteúdo em pouco tempo, aulas com slides cheios de texto e a
regra do professor de que **errar uma questão de um objetivo de aprendizagem faz perder o objetivo inteiro**.

Clara não gostava de IA. Lúcia não é programadora. Mesmo assim, Lúcia estudou duas a três horas por dia com o Claude
para conseguir ensinar a filha e depois montou um guia de estudo do jeito de Clara, que é visual: esquemas para
redesenhar, exemplos da vida real, pegadinhas, questões e folhas de resumo para imprimir. A primeira versão saiu num
dia, com um pedido de quatro frases no chat; depois Lúcia passou para o Claude Code para ter partes interativas.
Toda semana Clara mandava fotos das anotações, e o guia era refeito e conferido no livro. A nota subiu mais de 10
pontos, de um D alto para perto de 80. Os objetivos que Clara tinha perdido na prova 2 voltaram todos certos na
prova 3.

(Personagens com nomes trocados. Os números acima são da história; **não foram medidos por este kit**. O exemplo que vem
no kit usa dados inventados.)

## A fórmula em 8 passos

| # | Passo | No kit |
|---|---|---|
| 1 | **Quem ensina aprende primeiro**: estude o ponto em que o aluno errou, com a IA explicando a partir da fonte | `estudo tutor`, prompt 4 |
| 2 | **Entender como o professor avalia**: o que faz perder ponto | `professor` no materia.json |
| 3 | **Entender como o aluno aprende**: visual, falado, vida real, escrita | `aluno.jeito` |
| 4 | **Partir do que ele já errou** | `estudo resultado --origem prova` |
| 5 | **Planejar antes de construir**: a IA pergunta o que não sabe, dá opções e fecha num resumo | prompts 1 e 2 → `plano.md` |
| 6 | **Guia por objetivo, só com o que está na fonte**: leitura, visual, vida real, pegadinhas, questões | `estudo adicionar` (recusa questão sem prova), `estudo guia` |
| 7 | **Toda semana: material novo e conferência** | `estudo semana`, prompt 5, `estudo respostas` |
| 8 | **Passar o bastão**: o aluno passa a usar sozinho | guia.html → `estudo importar`, prompt 8 |

`python3 -m estudo passos` mostra o estado de cada passo, calculado dos seus dados.

## O teste dos métodos, às claras

Ninguém sabe de antemão qual método funciona para cada aluno. O kit testa e mostra tudo:

1. Antes de estudar um objetivo, o método é escolhido e **anotado no diário com o motivo** (`estudo proximo --anotar`).
   O kit alterna entre os métodos que combinam com o jeito do aluno e um controle (reler e grifar), para o teste ser justo.
2. O resultado conta para o método anotado por último naquele objetivo.
3. "Dominado" segue a regra do professor (acertar todas, se for assim que ele corrige).
4. Com menos de 3 objetivos, o método aparece como **"pouco dado"** e nunca como o melhor. Para dizer que um está na frente,
   são precisos dois métodos com dados e 20 pontos de diferença.
5. O diário (`diario.jsonl`) só recebe linhas novas, nunca apaga; `estudo diario` mostra tudo.

Métodos: ver e redesenhar · explicar em voz alta · exemplo da vida real · questões sem consultar · reler e grifar (controle).

## Quem escreve e quem confere

**O kit não lê foto nem escreve conteúdo.** Quem transcreve as anotações e escreve objetivos e questões é você ou a IA
(chat, Claude Code, Codex ou o cérebro do seu Jarvis). O kit **organiza, confere e registra**:

- cada questão diz de qual fonte saiu e copia o trecho; o kit procura esse trecho no texto da fonte e **recusa** a questão
  se ele não existir (sem diferença de acento ou maiúscula);
- resposta preenchida pelo aluno que não bate com a fonte é apontada antes de virar material de estudo;
- a IA não cria questão extra "de cabeça": quando falta questão, falta fonte.

## Quatro jeitos de usar

| Jeito | Para quem | Como |
|---|---|---|
| **Chat** (qualquer IA) | quem não quer instalar nada | `python3 -m estudo prompts` (8 prompts, PT/EN/ES) ou copie de `estudo/prompts/` |
| **App visual** | o aluno | `guia.html`: abre no celular ou no computador, sem internet |
| **Claude Code / Codex** | quem ensina e quer o agente fazendo o trabalho | skill em `skill/estudo-do-seu-jeito/` |
| **Jarvis (INTELECTO v2)** | quem já tem o assistente | plugin `estudo`: 6 ferramentas |

## Quanto custa

O guia e o kit são gratuitos. Você precisa de um chat de IA, e dá para começar com um gratuito. O Claude Code, que é opcional, é pago: confira o preço no site oficial. O kit não faz cobrança por uso.

- **🧠 IA:** Explica a matéria a você, ajuda no plano, passa as fotos das anotações para texto e escreve as questões. Cada conversa gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** Confere se o trecho citado está na fonte, escolhe o método, monta o app do aluno, o placar e o plano da prova. Roda no computador, sem gastar IA.

## O que vem no kit

Este kit serve para você ajudar seu filho ou aluno a estudar do jeito que ele aprende, com questões tiradas do material da aula, mesmo sem dominar a matéria. Para isso, você recebe:

**As peças principais**

- **[8 pedidos prontos para a IA](estudo/prompts)**: guiam a conversa com a IA: planejar, aprender antes de ensinar, montar a semana, conferir respostas e passar o bastão.
- **[App de estudo do aluno](estudo/guia_html.py)**: mostra leitura, esquemas, vida real, pegadinhas e questões numa página que abre sem internet e imprime a folha de resumo.
- **[Conferência na fonte](estudo/verificador.py)**: procura no material da aula o trecho citado em cada questão, recusa se não achar e aponta resposta do aluno que não bate.
- **[Placar dos métodos de estudo](estudo/experimento.py)**: sugere um método por objetivo, diz o motivo e mostra quantos o aluno dominou com cada um, avisando se há pouco dado.
- **[Plano até a prova](estudo/plano.py)**: divide os objetivos pelos dias que faltam, começa pelo que o aluno errou e deixa o último dia para a revisão geral.
- **[Painel dos 8 passos](estudo/formula.py)**: mostra quais passos da fórmula já foram feitos, o que falta e como fazer cada um, a partir dos seus registros.

**O que vem junto**

- **[Instruções para o Claude Code ou o Codex](skill/estudo-do-seu-jeito/SKILL.md)**: ensina a IA a planejar antes, usar só o material da aula e operar o kit com você, passo a passo.
- **[Matéria de exemplo](estudo/exemplo)**: traz uma aula de biologia com dados inventados, em português, inglês e espanhol, para você ver o kit funcionando.
- **[Ligação com o assistente Jarvis](estudo/intelecto_plugin.py)**: leva 6 funções do kit, como placar e plano da prova, para quem já usa o INTELECTO v2, um assistente pessoal de IA.
- **[Testes automáticos](testes/test_estudo.py)**: conferem se as partes do programa seguem as regras, como recusar questão sem prova e não esquecer objetivo no plano.

---

## Instalação técnica

### Em 1 minuto

Precisa de Python 3.10 ou mais novo. Nenhum pacote para instalar.

```bash
git clone https://github.com/inematds/estudo-do-seu-jeito && cd estudo-do-seu-jeito
python3 -m estudo demo --pasta ~/estudo-demo     # exemplo com dados inventados
# abra ~/estudo-demo/guia.html no navegador
python3 -m estudo placar --pasta ~/estudo-demo
```

Para a sua matéria (os dados ficam em `~/.estudo-do-seu-jeito`, fora do repositório):

```bash
python3 -m estudo nova "Biologia"
python3 -m estudo prompts 1                       # planejar no chat
python3 -m estudo semana anotacoes-aula-5.txt     # fonte da semana
python3 -m estudo adicionar objetivos.json        # recusa questão sem prova na fonte
python3 -m estudo proximo --anotar                # método de cada objetivo, com o porquê
python3 -m estudo guia                            # ~/.estudo-do-seu-jeito/guia.html
python3 -m estudo importar resultados.json        # o que o aluno fez no app
python3 -m estudo plano-prova --data 2026-12-05
```

Qualquer comando aceita `--json` (para agentes) e `--pasta` (uma pasta por matéria).

### Skill no Claude Code

```bash
mkdir -p ~/.claude/skills && cp -r skill/estudo-do-seu-jeito ~/.claude/skills/
```

Depois, dentro da pasta do kit: "use a skill estudo-do-seu-jeito e me ajude a montar o guia da minha filha".
Sem a skill, funciona colando o prompt 3 (`python3 -m estudo prompts 3`). No Codex: peça para ler o
`skill/estudo-do-seu-jeito/SKILL.md` e seguir.

### Plugin do INTELECTO v2 (seu Jarvis)

```bash
pip install git+https://github.com/inematds/estudo-do-seu-jeito
INTELECTO_PLUGINS=estudo ESTUDO_PASTA=~/.estudo-do-seu-jeito python3 -m intelecto
```

Ferramentas: `estudo_passos`, `estudo_placar`, `estudo_proximo_metodo`, `estudo_registrar_resultado`,
`estudo_conferir`, `estudo_plano_prova`. Nenhuma roda comando nem lê fora da pasta da matéria; as que gravam só
acrescentam linhas no diário. Pelo Telegram do Jarvis, o aluno pode mandar "fiz 3 de 3 em respiração" e
perguntar "qual método está funcionando?".

### Como está montado

| Arquivo | O que faz |
|---|---|
| `estudo/dados.py` | pasta da matéria, materia.json, fontes, diário (só acrescenta) |
| `estudo/verificador.py` | confere trecho na fonte, opções, respostas do aluno |
| `estudo/experimento.py` | placar dos métodos, escolha do próximo com o motivo |
| `estudo/formula.py` | os 8 passos e o estado de cada um |
| `estudo/plano.py` | plano dia a dia até a prova |
| `estudo/guia_html.py` | o app do aluno (HTML único) |
| `estudo/ferramentas.py`, `intelecto_plugin.py` | ferramentas para agentes e o plugin do Jarvis |
| `estudo/prompts/{pt,en,es}/` | os 8 prompts para o chat |
| `estudo/exemplo/` | a matéria de exemplo (biologia, dados inventados) |

Testes: `python3 -m pytest -q testes` (42 testes: conferência na fonte, regra do objetivo inteiro, placar com amostra pequena, plano sem objetivo esquecido, importação do app, plugin do INTELECTO e a ausência de fonte de inspiração no repositório).

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Planejar no chat e fechar o resumo em `plano.md` | `python3 -m estudo prompts 1` e `prompts 2` | 🧠 você + IA |
| 2 | Criar a matéria e preencher professor e aluno | `python3 -m estudo nova "Biologia"` | ⚙️ kit |
| 3 | Quem ensina estuda o ponto fraco | `python3 -m estudo prompts 4` → `python3 -m estudo tutor --objetivo <id> --minutos 60` | 🧠 você + IA |
| 4 | Transcrever as fotos da semana para `fontes/` | `python3 -m estudo prompts 5` → `python3 -m estudo semana aula-5.txt` | 🤖 IA |
| 5 | Objetivos e questões com o trecho da fonte | `python3 -m estudo adicionar objetivos.json` | 🤖 IA + ⚙️ kit confere |
| 6 | Método de cada objetivo, com o porquê | `python3 -m estudo proximo --anotar` | ⚙️ kit |
| 7 | Gerar o app do aluno | `python3 -m estudo guia` | ⚙️ kit |
| 8 | O aluno estuda e exporta o resultado | `guia.html` → `python3 -m estudo importar resultados.json` | 🧠 aluno |
| 9 | Ver o placar e o plano até a prova | `python3 -m estudo placar` · `plano-prova --data AAAA-MM-DD` | ⚙️ kit |
| 10 | Conferir respostas que o aluno preencheu | `python3 -m estudo respostas respostas.json` | ⚙️ kit |

Toda semana repete do passo 4 ao 10. `python3 -m estudo passos` mostra onde você está.

## Limites desta versão (v0.1)

- Os comandos estão em português; o app do aluno sai em PT, EN ou ES (campo `"idioma"` no `materia.json`; exemplo: `python3 -m estudo demo --idioma en`); os prompts estão em PT, EN e ES.
- O kit não lê imagem: a transcrição das fotos é feita pela IA ou por você (prompt 5).
- A conferência acha o trecho na fonte, mas não garante que a fonte esteja certa nem que o trecho prove a resposta;
  quando nenhuma palavra da resposta aparece no trecho, ela avisa.
- O placar compara objetivos diferentes, que têm dificuldades diferentes: é uma pista honesta, não um experimento científico.
- Os resultados do app ficam no navegador até você exportar e importar.

## Licença

MIT.
