### Você pode pegar um template de autor [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/archetypes/authors.md?plain=1).

Cada autor é representado por um arquivo **Markdown**, que utiliza **front matter em YAML** (o bloco entre `---`).

É nesse front matter que ficam todas as informações estruturadas sobre o autor.

## Nome do Arquivo

O nome do arquivo deve corresponder ao úsuario do autor, usando `_` no lugar de espaços.

Respeite maiúsculas e minúsculas e evite caracteres especiais, como aspas, dois pontos, vírgulas e parênteses.

Caso exista mais de um autor com o mesmo nome e o mesmo usuário nas plataformas em que esteja presente, utilize um sufixo descritivo para desambiguação, como o nome do círculo que faz parte, a função ou outro identificador curto.

## Campos YAML

### title

Nome do autor (não confunda com o nome do arquivo!).

```yaml
title: "Heruzinyo"
```

### sns *(Opcional)*

Redes sociais oficiais do autor.

* `name` → Nome da rede social.
  * Utiliza a lista de serviços para o ícone. Vocẽ pode ver a lista de serviços disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/icon.yaml), caso o serviço não esteja na lista vocẽ pedir para adicionar.
* `url` → Link para a rede social.

```yaml
sns:
  - name: "Discord"
    url: "discord://-/users/320975452199976961"
```

## Descrição do Autor

Logo abaixo do front matter, vem a descrição em **Markdown**:

```md
Tradutor de jogos furry, e a pessoa que criou esse site.
```

## Foto de Perfil *(Opcional)*

Imagem principal do autor usada no site.

A foto de perfil deve ficar em /static/authors/, e deve ter o mesmo nome do arquivo Markdown do autor.

A foto de perfil deve ser 256x256 em formato JPG.

Priorize imagens MozJPEG com qualidade 85.

> Você pode utilizar o [Squoosh](https://squoosh.app/) para converter.

* `/static/authors/Heruzinyo.jpg`