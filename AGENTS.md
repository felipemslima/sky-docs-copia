# AGENTS.md

Instruções pra qualquer agente de IA (Claude Code, Copilot, etc.) editando este repositório.

Este é o **repositório de conhecimento da equipe SkyRats** (site MkDocs, publicado via GitHub Pages). Existe porque muito conhecimento do time já se perdeu quando gente se formou. A maior parte do conteúdo daqui será escrita por IA — por isso estas regras são mais rígidas que o normal: não tem um humano dono do conteúdo revisando cada frase antes de você escrever.

## Contexto que você precisa saber antes de escrever qualquer página

Este time já tem um caso documentado de documentação apodrecida: a pasta `docs/` do repo `sky_ws2` descrevia uma arquitetura que não era mais a que rodava (bridge antigo, parâmetros antigos), e ninguém percebeu até alguém comparar com o código de verdade. A causa não foi falta de doc — foi doc **desconectada do que mudou**, sem data, sem indicação de contra o que foi verificada, e sem processo que forçasse atualização.

As regras abaixo existem pra este repositório não repetir isso.

## Regras obrigatórias

### 1. Toda página técnica leva data de verificação

No topo da página (ou da seção, se a página cobrir vários tópicos), indique quando e contra o quê a informação foi checada:

```markdown
> [!note] Verificado em 2026-07-14 contra `sky_ws2` commit `abc1234`
```

Se você está documentando um comportamento de código, **leia o código de verdade** antes de escrever — não documente de memória, de treinamento, ou por inferência do nome da função. Se não conseguiu verificar (ex: hardware não disponível), diga isso explicitamente na página em vez de escrever como se fosse fato confirmado.

### 2. Uma fonte de verdade por tópico — sem duplicar explicação

Antes de criar página nova, procure se já existe algo sobre o assunto (`grep`/busca no repo). Se existe:
- Atualize a existente, não crie uma segunda versão.
- Se o tópico mudou de comportamento, **não delete o histórico de decisão** — mova a versão antiga pra uma entrada em `docs/decisoes/` (ver formato ADR lá) e deixe a página atual só com o estado corrente.

Duas páginas explicando a mesma coisa de jeitos ligeiramente diferentes é exatamente como a doc do `sky_ws2` acumulou 3 versões conflitantes da mesma transformação de coordenadas. Não repita isso aqui.

### 3. Registrar toda página nova em `nav:` no `mkdocs.yml`

Página fora do `nav` não aparece no menu — vira órfã, achável só por link direto ou busca full-text. Toda página nova precisa de uma entrada em `nav:`.

### 4. Links: Markdown relativo padrão, não wikilinks

MkDocs não resolve `[[wikilink]]` nativamente. Use:

```markdown
[texto do link](../software/ros2-dds.md)
```

Caminho relativo ao arquivo atual, terminando em `.md`.

### 5. Citação de código: arquivo + linha, não paráfrase solta

Ao descrever comportamento de código, cite `caminho/arquivo.py:123` (ou trecho curto), não apenas "o bridge faz X". Isso permite quem lê depois conferir se ainda é verdade sem re-fazer a investigação do zero.

### 6. Estrutura de pastas

```
docs/
├── index.md
├── contribuindo.md
├── onboarding.md
├── hardware/
├── software/
├── voo/
└── decisoes/
```

Não invente hierarquia nova sem necessidade clara. Se um tópico não se encaixa em nenhuma pasta existente, é sinal de discutir com o time antes de criar categoria nova — não decida sozinho.

### 7. Idioma e tom

- Português do Brasil, termos técnicos da área em inglês quando é o padrão (ROS2, EKF, topic, node, etc.) — não traduzir força.
- Didático: quem lê pode ser calouro sem contexto nenhum. Prefira exemplo concreto a definição abstrata.
- Sem enrolação. Frase longa não é sinal de rigor.

### 8. Admonitions disponíveis

Tema Material + `pymdownx` já habilitados. Use pra sinalizar status da informação:

```markdown
!!! warning "Não verificado em hardware"
    Só testado em SITL, comportamento em voo real pode diferir.

!!! danger "Informação desatualizada — não seguir"
    Substituída em 2026-07-01, ver [página atual](link.md).
```

### 9. O que não fazer

- Não escrever página "genérica" só pra preencher a estrutura — melhor deixar o placeholder `Em construção` do que inventar conteúdo raso pra parecer completo.
- Não apagar conteúdo existente sem entender por que estava lá — se parece errado ou obsoleto, mova pra `decisoes/` com nota do porquê, não delete direto.
- Não documentar código que você não leu. "Provavelmente faz X" não é documentação, é chute — e chute nesse repo vira fonte de verdade pra quem não vai checar de novo.

## Quando algo aqui conflitar com o pedido de um humano na conversa

Peça humana explícita ganha. Estas regras existem pra guiar o caso padrão (edição autônoma ou pouco supervisionada), não pra travar decisão consciente de quem está pedindo o trabalho.
