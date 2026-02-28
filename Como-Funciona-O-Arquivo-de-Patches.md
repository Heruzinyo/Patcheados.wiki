### Você pode pegar um template de patch [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/archetypes/patches.md?plain=1).

Cada patch é representado por um arquivo **Markdown**, que utiliza **front matter em YAML** (o bloco entre `---`).

É nesse front matter que ficam todas as informações estruturadas sobre o patch.

## Nome do Arquivo

O nome do arquivo do patch define **quem é o dono do patch**.

Ele deve usar **exatamente os mesmos nomes** dos autores ou dos círculos informados nos campos `author` ou `circle`, usando `_` no lugar de espaços e `&` para separar cada um.

* `Nanaluki_&_BMatSantos.md`

Respeite maiúsculas e minúsculas e evite caracteres especiais, como aspas, dois pontos, vírgulas e parênteses.

O arquivo do patch **deve ficar dentro da pasta do jogo**, usando o mesmo nome do arquivo Markdown do jogo.

* `/content/patches/Danganronpa_Trigger_Happy_Havoc/Despair_Raid.md`

Se existir mais de um patch com o mesmo nome para o mesmo jogo, adicione um subtítulo ao nome do arquivo para diferenciá-los.

Esse subtítulo deve ser informado usando `title_type: version`, exceto quando o patch possuir um título traduzido completo.

* `/content/patches/Echo/KURAGE_STUDIO.md`
* `/content/patches/Echo/KURAGE_STUDIO_Rev.md`

## Campos YAML

### game

Nome do arquivo Markdown do jogo.

```yaml
game: "Danganronpa_Trigger_Happy_Havoc"
```

### circle

Lista de círculos responsáveis pelo patch. Sempre em lista, mesmo com apenas um item.

Cada item deve ser o nome do arquivo Markdown do círculo correspondente.

> Pelo menos um dos campos `circle` ou `author` deve existir.

```yaml
circle:
  - "Despair_Raid"
```

### author

Lista de autores responsáveis pelo patch. Sempre em lista, mesmo com apenas um item.

Cada item deve ser o nome do arquivo Markdown do autor correspondente.

> Pelo menos um dos campos `circle` ou `author` deve existir.

```yaml
author:
  - "Hinrong"
```

### title *(Opcional)*

Nome customizado exibido para o patch.

Esse campo pode ser usado para fornecer um título traduzido do jogo ou adicionar um subtítulo que identifique uma versão específica do patch.

```yaml
title: "Danganronpa: O Colégio da Esperança e os Estudantes do Desespero"
```

### title_type *(Opcional)*

Define como o campo `title` será aplicado ao nome original do jogo.

* `translation` → Substitui completamente o nome original do jogo.
* `version` → Adiciona o `title` em parênteses após o nome original do jogo.

```yaml
title_type: translation
```

### publisher *(Opcional)*

Lista de distribuidoras do patch. Sempre em lista, mesmo com apenas um item.

```yaml
publisher:
  - "PO.B.R.E."
```

### platforms

Lista de todas as plataformas suportadas pelo patch. Sempre em lista, mesmo com apenas um item.

Vocẽ pode ver a lista de plataformas disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/search.yaml), caso a plataforma não esteja na lista vocẽ pedir para adicionar.

```yaml
platforms:
  - "Sony PlayStation Portable"
```

### lost_source *(Opcional)*

Indica que o patch original foi perdido, mas ainda existe algum tipo de acesso indireto, como reuploads feitos por terceiros ou cópias preservadas no Wayback Machine e sites similares.

* `true` → Marca patch como Lost Source.
* `false` ou ausente → Nada.

```yaml
lost_source: true
```

### lost_media *(Opcional)*

Indica que o patch (ou uma versão especifíca) está completamente perdido.

* `true` → Marca patch como Lost Media.
* `false` ou ausente → Nada.

```yaml
lost_media: true
```

### official *(Opcional)*

Indica que o patch foi oficialmente integrado ao jogo.

* `true` → Marca patch como Oficial.
* `false` ou ausente → Nada.

```yaml
official: true
```

### mtl *(Opcional)*

Indica que o patch utiliza Machine Translation (MTL), total ou parcialmente.

* `true` → Marca patch como MTL.
* `false` ou ausente → Nada.

```yaml
mtl: true
```

### ai_dub *(Opcional)*

Indica que o patch utiliza dublagem gerada por Inteligência Artificial, total ou parcialmente.

* `true` → Marca patch como Dub IA.
* `false` ou ausente → Nada.

```yaml
ai_dub: true
```

### external *(Opcional)*

Indica que o patch é disponibilizado de forma externa ao jogo, como vídeos ou documentos com a tradução.

* `true` → Marca patch como EXT.
* `false` ou ausente → Nada.

```yaml
external: true
```

### status

Status de desenvolvimento geral.

* `Concluído`
* `Em Desenvolvimento`
* `Alpha`
* `Pausado`
* `Cancelado`

```yaml
status: "Em Desenvolvimento"
```

### origin

Idioma principal no qual o patch se baseou.

Vocẽ pode ver a lista de idiomas disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/search.yaml), caso o idioma não esteja na lista vocẽ pedir para adicionar.

```yaml
origin: "Inglẽs"
```

### subs

Disponibilidade das legendas.

* `true` → Todas as legendas traduzidas.
* `partial` → Legendas parcialmente traduzidas.
* `false` → Legendas não traduzidas
* `none` ou ausente → Jogo sem legendas para serem traduzidas.

```yaml
subs: true
```

### graphics

Disponibilidade dos gráficos.

* `true` → Todos os gráficos traduzidos.
* `partial` → Gráficos parcialmente traduzidos.
* `false` → Gráficos não traduzidos
* `none` ou ausente → Jogo sem gráficos para serem traduzidos.

```yaml
graphics: partial
```

### dub

Disponibilidade da dublagem.

* `true` → Dublagem total feita.
* `partial` → Dublagem parcialmente feita
* `false` → Sem dublagem.
* `none` ou ausente → Jogo sem dublagem para ser feita.

```yaml
dub: false
```

### credits

Lista de créditos do patch, organizada por categorias.

Cada categoria representa uma área, como Direção, Dublagem, Revisão, Programação, etc.

Os créditos podem ser informados apenas pelos nomes dos arquivos Markdown ou com informações adicionais, quando necessário.

* `character` *(Opcional)* → Usado em dublagens para indicar o papel desempenhado (nomes de personagens devem estar no idioma original).
* `circle` *(Opcional)* → Usado em casos raros em que o crédito se refere a um círculo, e não a um membro individual.

```yaml
credits:
  "Direção":
    - "Hinrong"
  "Dublagem":
    - name: "Tanekoshima"
      character: "JEVIL"
  "Revisão":
    - name: "Zero_Corpse"
      circle: true
```

### download

Lista de downloads disponíveis para o patch.

Cada item representa **uma versão específica** do patch, devendo priorizar sempre a versão mais atualizada, salvo quando existirem variantes distintas.

* `platform` → Plataforma do download.
* `type` → Tipo de download.
  * `official` → Para patches integrados oficialmente no jogo.
  * `mirror` → Espelho do download principal.
  * `backup` → Backup do download principal.
  * Ausente → Download principal.
* `provider` → Onde o download está hospedado.
  * Utiliza a lista de serviços para o ícone. Vocẽ pode ver a lista de serviços disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/icon.yaml), caso o serviço não esteja na lista vocẽ pedir para adicionar.
  * Caso esse campo esteja ausente irá usar o Patcheados como provedor do download. Isso é apenas para downloads que temos permissão de fazer redistribuição direta.
* `variant` *(Opcional)* → Variação do patch.
* `format` → Formato do patch.
* `version` → Versão do patch.
* `gameversion` → Versão do jogo para qual o patch foi feito.
* `region` → Região do jogo para qual o patch foi feito.
* `completion` → Porcentagem de conclusão do patch.
* `release` → Data de lançamento do patch no formato **DD/MM/AAAA**.
* `url` → Link para download.
* `sha256`*(Opcional)* → Hash SHA-256 do patch. Use apenas no download principal disponível.
* `archive` *(Opcional)* → Indicador de Reupload Não Oficial.
  * `true` → Define como Reupload Não Oficial.
  * `false` → Nada.

```yaml
download:
  - platform: "PC"
    type: "mirror"
    provider: "Google Drive"
    variant: "Alternativa"
    format: "Instalador"
    version: "2.0"
    gameversion: "1.0"
    region: "GLOBAL"
    completion: "100%"
    release: "07/04/2025"
    url: "https://drive.google.com/drive/folders/1BGSeK_2jto9_tfo5ysKA0TBUvrEo-NRv?usp=drive_link"
    sha256: "933ebfdc807dfc8b7d2829f7b6613dacc8606fea472b5d0383f241eb359d5cd7"
    archive: false
```

### resource

Recursos adicionais relacionados ao patch.

Pode incluir guias, arquivos extras ou páginas externas.

* `name` → Nome do recurso.
* `provider` → Onde o recurso está hospedado.
  * Utiliza a lista de serviços para o ícone. Vocẽ pode ver a lista de serviços disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/icon.yaml), caso o serviço não esteja na lista vocẽ pedir para adicionar.
* `format` *(Opcional)* → Formato do arquivo.
* `url` → Link para o recurso.

```yaml
resource:
  - name: "Guia na Steam"
    provider: "Steam"
    format: "zip"
    url: "https://steamcommunity.com/sharedfiles/filedetails/?id=3265838690"
```

### install

Instruções de instalação do patch.

* `platform` → Plataforma à qual o tutorial se aplica.
* `tutorial` → Tutorial genérico ou customizado.
  * Utiliza a lista de instalações para o tutorial genérico. Vocẽ pode ver a lista de instalações disponíveis [aqui](https://github.com/Heruzinyo/Patcheados/blob/main/data/install.yaml), caso a instalação não esteja na lista vocẽ pedir para adicionar (se for genérica o suficiente).

```yaml
install:
  - platform: "PC"
    tutorial: generic_installer
  - platform: "Sony PlayStation Portable"
    tutorial:
      - "Pegue o arquivo xdelta."
```

### license

Licença ou termos de uso do patch.

Pode ser usada para informar restrições ou permissões específicas.

Exemplos de termos comumente usados para descrever licenças:

* Uso Comercial: Permitido / Proibido
* Redistribuição: Permitida / Proibida
* Créditos: Obrigatórios / Não Necessários
* Edições: Permitidas / Proibidas
* Mesma Licença: Obrigatória / Não Necessária

```yaml
license:
  - "Uso Comercial: Proibido"
```

### progress

Progresso do patch por partes do jogo.

* `label` → Nome da seção.
* `value` → Porcentagem (Use `.` no lugar de `,`).

```yaml
progress:
  - label: "Prólogo"
    value: "100%"
```

### screenshots

Lista de screenshots do patch.

Priorize imagens MozJPEG com qualidade 85, sem marca d'água.

> Você pode utilizar o [Squoosh](https://squoosh.app/) para converter.

Os arquivos devem estar dentro da pasta **/static/games/** do jogo, em uma subpasta com o mesmo nome do arquivo do patch.

* `/static/games/Danganronpa_Trigger_Happy_Havoc/Despair_Raid/screenshot1.jpg`

```yaml
screenshots:
  - "screenshot1.jpg"
```

## Descrição do Patch

Logo abaixo do front matter, vem a descrição em **Markdown**:

```md
Baseado na tradução do Project Zetsubou.
```