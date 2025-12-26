### Você pode pegar um template de jogo [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/archetypes/games.md?plain=1).

Cada jogo é representado por um arquivo **Markdown**, que utiliza **front matter em YAML** (o bloco entre `---`).

É nesse front matter que ficam todas as informações estruturadas sobre o jogo.

## Nome do Arquivo

O nome do arquivo deve corresponder ao nome original do jogo, usando `_` no lugar de espaços.

Respeite maiúsculas e minúsculas e evite caracteres especiais, como aspas, dois pontos, vírgulas e parênteses.

Caso exista mais de um jogo com o mesmo nome, utilize a desambiguação oficial.

Se não houver uma desambiguação oficial, adicione o ano de lançamento a partir da segunda versão.

* `Resident_Evil_4.md` → O remake lançado em 2023.
* `Resident_Evil_4_2005.md` → A versão original de GameCube/PS2.

## Campos YAML

### title

Nome do jogo (não confunda com o nome do arquivo!).

```yaml
title: "Danganronpa: Trigger Happy Havoc"
```

### language

Idioma principal em que o jogo foi escrito.

Vocẽ pode ver a lista de idiomas disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/search.yaml), caso o idioma não esteja na lista vocẽ pedir para adicionar.

```yaml
language: "Japonês"
```

### developer

Lista de desenvolvedoras do jogo. Sempre em lista, mesmo com apenas um item.

```yaml
developer:
  - "Spike Chunsoft"
```

### publisher

Lista de distribuidoras do jogo. Sempre em lista, mesmo com apenas um item.

```yaml
publisher:
  - "Spike Chunsoft"
```

### nsfw *(Opcional)*

Define se o jogo possui conteúdo adulto.

* `true` → Mostra aviso de NSFW.
* `false` ou ausente → Sem aviso.

```yaml
nsfw: true
```

### release

Data de lançamento do jogo no formato **DD/MM/AAAA**.

Para jogos em acesso antecipado, a data deve ser da versão mais recente, após o acesso antecipado acabar, a data deve ser do primeiro lançamento sem estar no acesso antecipado.

```yaml
release: "25/11/2010"
```

### version

Versão mais recente disponível do jogo.

```yaml
version: "1.0"
```

### region

Lista de regiões onde o jogo foi lançado ou distribuído. Sempre em lista, mesmo com apenas um item.

Vocẽ pode ver a lista de regiões disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/search.yaml), caso a região não esteja na lista vocẽ pedir para adicionar.

```yaml
region:
  - "GLOBAL"
```

### players

Quantidade máxima de jogadores.

```yaml
players: "1"
```

### platforms

Lista de todas as plataformas suportadas pelo jogo. Sempre em lista, mesmo com apenas um item.

Vocẽ pode ver a lista de plataformas disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/search.yaml), caso a plataforma não esteja na lista vocẽ pedir para adicionar.

```yaml
platforms:
  - "Sony PlayStation Portable"
```

### sns *(Opcional)*

Redes sociais oficiais do jogo.

* `name` → Nome da rede social.
  * Utiliza a lista de serviços para o ícone. Vocẽ pode ver a lista de serviços disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/icon.yaml), caso o serviço não esteja na lista vocẽ pedir para adicionar.
* `url` → Link para a rede social.

```yaml
sns:
  - name: "Steam"
    url: "https://store.steampowered.com/app/413410/Danganronpa_Trigger_Happy_Havoc/"
```

### tags

Tags usadas para organização, busca e filtros no site.

Vocẽ pode ver a lista de tags disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/search.yaml), caso a tag não esteja na lista vocẽ pedir para adicionar.

```yaml
tags:
  - "visual_novel"
```

## Descrição do Jogo

Logo abaixo do front matter, vem a descrição em **Markdown**:

```md
Hope's Peak Academy é o lar dos mais brilhantes alunos...
```

## Capa

Imagem principal do jogo usada no site.

A capa do jogo deve ficar em **/static/games/**, em uma pasta com o mesmo nome do arquivo Markdown.

A capa deve ser 460x215 ou 920x430 em formato **JPG**, seu nome dever exatamente `grid.jpg`.

Você pode utilizar uma imagem do [SteamGridDB](https://www.steamgriddb.com/) ou fazer uma por conta própria caso não exista.

Priorize imagens MozJPEG com qualidade 85.

> Você pode utilizar o [Squoosh](https://squoosh.app/) para converter.

* `/static/games/Danganronpa_Trigger_Happy_Havoc/grid.jpg`