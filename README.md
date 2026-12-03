# design-ON1X

Biblioteca de componentes HTML do design system.

**Acesse:** https://caiogbdesign.github.io/design-ON1X/

Os componentes aparecem em uma grade. Clique em **editar** em um deles, ajuste os knobs e use **Copiar HTML** para colar no Claude Design, ou **Aplicar** para ver o resultado na grade.

## Como adicionar um componente

1. Crie um arquivo em `components/`, por exemplo `components/alert.html`, com o `<style>` e o HTML do componente.
   Use valores fixos no CSS, com o estilo do Light em regras `[data-theme="light"]`, e marque os trechos editáveis com `{{nome}}`.
   Todos ficam na mesma página, então prefixe as classes com o nome do componente, como `.alert-warning .title`, para um não afetar o outro.
2. Adicione uma entrada em `components.json`:

```json
{
  "id": "alert",
  "name": "Alert",
  "category": "Feedback",
  "file": "components/alert.html",
  "description": "Mensagem de aviso.",
  "knobs": [
    { "name": "text", "label": "Texto", "type": "text", "default": "Algo deu certo." },
    { "name": "tone", "label": "Tom", "type": "select", "options": ["success", "danger"], "default": "success" }
  ]
}
```

   Para o componente aparecer na grade, acrescente `"grid": { "title": "Alert" }`. O `"values"` opcional muda como ele aparece ali, por exemplo `"values": { "bottomLeft": false }`. O `"options"` opcional cria o select da célula, por exemplo `"options": [{ "id": "glow-small", "label": "Glow" }]`. O `"group"` define o grupo no menu da lateral (Feedback, Ações, Formulários, Navegação ou Exibição; sem ele, vai para Outros), e o `"navTitle"` opcional troca o nome mostrado ali. Com `"wide": true`, a célula ocupa duas colunas, para componentes largos; com `"full": true`, ocupa a linha inteira (como a Tabela). O `"state"` opcional dá a cada modelo do select da célula um submenu (com seta, como no Dropdown) com os valores de um knob, aplicados a todos os modelos da célula. Serve para um toggle, por exemplo `"state": { "knob": "disabled", "label": "Estado", "options": [{ "value": false, "label": "Habilitado", "hideInLabel": true }, { "value": true, "label": "Desabilitado" }] }`, ou para um select, como as cores do Badge (`"value": "Error"`). Com `"first": true`, a ordem se inverte: o select lista os valores e cada um abre os modelos (Badge: cor › tipo). O select fechado mostra o valor junto do modelo ("Glass · Desabilitado"), menos as opções com `"hideInLabel": true`.
   Para partes opcionais, use um knob `"type": "toggle"` (com `"default": true` ou `false`) e envolva o trecho com `{{#nome}}...{{/nome}}`.
   Ele só aparece, inclusive no "Copiar HTML", com o toggle ligado. `{{^nome}}...{{/nome}}` faz o contrário.
   `{{#a|b}}...{{/a|b}}` aparece se qualquer um dos toggles estiver ligado, útil para esconder um grupo quando todos os itens dele estão desligados.
   Para um knob `"type": "select"`, `{{#nome_Opção}}...{{/nome_Opção}}` aparece só com aquela opção escolhida, por exemplo `{{#temperature_Frio}}`. No nome da opção ficam só letras sem acento, números e `_`: a opção `+1 dias` vira `{{#days_1dias}}`.
   Um knob `"type": "color"` mostra as cores do `colors.json` no tema atual e guarda o nome da cor escolhida; no template, use `{{nomeDark}}` e `{{nomeLight}}` para o valor dela em cada tema.
   Um knob `"type": "list"` repete o trecho `{{@nome}}...{{/nome}}` para cada item, com `{{text}}` e o toggle `{{#show}}` de cada um. Dentro dele, `{{#first}}` marca o primeiro item ligado, e fora dele `{{#nomeAny}}` diz se algum item está ligado.
   Um knob `"type": "table"` edita uma tabela `{ "series": [nomes], "rows": [{ "label", "values": [um por série] }] }`: a primeira linha do painel tem os nomes das séries e cada linha seguinte, os valores daquele rótulo. O botão `addLabel` acrescenta uma série, até `maxSeries` (padrão 4). No template, `{{nome}}` recebe a tabela em JSON, para usar num atributo como `data-chart="{{nome}}"`.
   Um knob `"type": "select"` com `"optionsFrom": "nome"` lista os nomes das séries desse knob `table`, depois da opção `allLabel`; renomear a série escolhida mantém a seleção.
   Um knob com `"when": "nome"` só aparece no painel enquanto esse toggle estiver ligado.
   Um campo com `"hideLabel": true` logo depois de um toggle aparece na mesma linha dele.
3. Faça o commit. O site se atualiza sozinho em cerca de 1 minuto.

## Tokens

As cores da sessão Cores ficam em `colors.json`. Em `palette` vai o hex de cada tom; em `groups`, cada cor aponta para um tom da paleta em `dark` e `light`, ou traz o hex direto quando não tem primitiva, com `opacity` opcional, e traz a `description` mostrada na tabela.

Os estilos da sessão Tipografia ficam em `typography.json`: `sample` é o texto de exemplo, e cada item de `styles` traz `name` e `size`, em pixels.

Os espaçamentos da sessão Espaçamentos ficam em `spacing.json`: cada item de `spacing` traz `name` e `value`, em pixels.

Os ícones da sessão Ícones ficam em `icons.json`: cada grupo de `groups` traz `name` e `icons`, e cada ícone traz `name`, `svg` e, se tiver cor própria (as categorias), `color`. Clicar na linha copia o SVG.

O arquivo `tokens.css` guarda cores, fontes, raios e espaçamentos, mas o site não o carrega mais, e nenhum componente usa essas variáveis.
