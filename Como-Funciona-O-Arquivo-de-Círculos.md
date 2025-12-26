### Você pode pegar um template de círculo [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/archetypes/circles.md?plain=1).

Cada círculo é representado por um arquivo **Markdown**, que utiliza **front matter em YAML** (o bloco entre `---`).

É nesse front matter que ficam todas as informações estruturadas sobre o círculo.

## Nome do Arquivo

O nome do arquivo deve corresponder ao nome original do círculo, usando `_` no lugar de espaços.

Respeite maiúsculas e minúsculas e evite caracteres especiais, como aspas, dois pontos, vírgulas e parênteses.

Caso exista mais de um círculo com o mesmo nome e o mesmo usuário nas plataformas em que esteja presente, utilize um sufixo descritivo para desambiguação, como o nome do jogo principal no qual traduziram ou outro identificador curto.

## Campos YAML

### title

Nome do círculo (não confunda com o nome do arquivo!).

```yaml
title: "Despair Raid"
```

### members

Lista de autores que fazem parte do círculo. Sempre em lista, mesmo com apenas um item.

Cada item deve ser o nome do arquivo Markdown do autor correspondente.

```yaml
members:
  - "Hinrong"
```

### sns *(Opcional)*

Redes sociais oficiais do círculo.

* `name` → Nome da rede social.
  * Utiliza a lista de serviços para o ícone. Vocẽ pode ver a lista de serviços disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/icon.yaml), caso o serviço não esteja na lista vocẽ pedir para adicionar.
* `url` → Link para a rede social.

```yaml
sns:
  - name: "Discord"
    url: "http://discord.gg/aNHbS9n"
```

## Descrição do Círculo

Logo abaixo do front matter, vem a descrição em **Markdown**:

```md
Grupo de tradução para a franquia Danganronpa.
```

## Logo *(Opcional)*

Imagem principal do círculo usada no site.

A logo deve ficar em /static/circles/, e deve ter o mesmo nome do arquivo Markdown do círculo.

A imagem pode ser de qualquer tamanho, contanto que seja em formato `PNG`.

* `/static/circles/Despair_Raid.png`