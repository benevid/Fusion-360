# Integração Claude + Fusion 360

![Integração Claude Code + Fusion 360](Imagem.png)

Este material mostra como conectar o **Claude** (Desktop ou Claude Code) ao **Autodesk Fusion 360**, permitindo criar, modificar e inspecionar geometria CAD por linguagem natural — do texto ao 3D.

## Como funciona

O que o Claude Desktop chama de "conector do Fusion" é um wrapper de UI em cima de um **servidor MCP que o próprio Fusion expõe localmente**. Ou seja, o Fusion sobe um endpoint HTTP na sua máquina e o Claude conversa direto com ele.

Isso **não** é um plugin de Claude Code — não existe `/plugin install fusion`. É um servidor MCP (Model Context Protocol).

O endpoint padrão é `http://127.0.0.1:27182/mcp` (Streamable HTTP, apenas local, sem autenticação).

## 1. Habilitar o MCP Server no Fusion

1. Abra o Fusion e acesse as **Preferências**
2. Navegue até **Geral > API**
3. No painel "Preferences for Scripting and Programming", marque o checkbox **Fusion MCP Server** e anote a porta — o padrão é **27182**

![Habilitando o Fusion MCP Server nas preferências do Fusion](fusion-mcp-preferences.png)

O Fusion precisa estar **aberto** para o servidor ficar disponível.

## 2a. Conectar pelo Claude Desktop

1. Clique no seu avatar e abra **Configurações**

   ![Menu do usuário no Claude Desktop com a opção Configurações](open-preferences.png)

2. Na seção **Aplicativo desktop > Extensões**, abra **Conectores** e clique em **Adicionar** (ou acesse o Diretório de conectores)

3. No Diretório, em **Conectores**, procure por "Fusion" e adicione o conector **Autodesk Fusion**

   ![Diretório de conectores com a busca por Fusion](add-conector.png)

4. Pronto — o **Autodesk Fusion** aparece na lista de conectores com o tipo "Desktop"

   ![Lista de conectores com o Autodesk Fusion habilitado](open-conectors.png)

## 2b. Conectar pelo Claude Code

Registre o servidor MCP via CLI:

```bash
# escopo local (só o projeto atual)
claude mcp add --transport http fusion http://127.0.0.1:27182/mcp

# ou escopo user, para valer em qualquer projeto
claude mcp add --transport http --scope user fusion http://127.0.0.1:27182/mcp
```

Verifique com `claude mcp list` no terminal, ou `/mcp` dentro da sessão.

Se preferir versionar a configuração no projeto, crie um `.mcp.json`:

```json
{
  "mcpServers": {
    "fusion": {
      "type": "http",
      "url": "http://127.0.0.1:27182/mcp"
    }
  }
}
```

> **Atenção:** o `"type"` não é opcional. Uma entrada com `url` mas sem `type` é erro de configuração — o Claude Code interpreta como stdio, pula o servidor e reclama.

## 3. Exemplo prático

Como teste, forneça ao Claude um desenho técnico — aqui usei o [modelo-teste.pdf](modelo-teste.pdf), um exercício clássico de modelagem — e peça algo como:

> Crie essa peça para mim no Fusion 360

O Claude interpreta as vistas e cotas do desenho e modela a peça diretamente no Fusion:

![Claude Code modelando a peça do desenho técnico no Fusion 360](fusion-claude.png)

A ferramenta `fusion_screenshot` é o que faz a diferença na prática: o modelo consegue **ver o viewport** e conferir o resultado, em vez de editar geometria às cegas.

## Pegadinhas

- **Mesma máquina.** O Fusion MCP roda localmente, exige o Fusion aberto e é desktop only — não funciona com o cliente web. Se você roda Claude Code em container ou em um servidor remoto, vai precisar de um túnel SSH reverso até a máquina onde o Fusion está rodando.
- **Licença.** A Autodesk posiciona o recurso como exclusivo para assinantes do Fusion, e há relatos na comunidade de que o MCP oficial passou para tier pago, quebrando workflows baseados na licença Personal. Se o checkbox não aparecer, ou der connection refused com tudo configurado corretamente, provavelmente é isso — nesse caso, os add-ins de bridge da comunidade (que executam Python na sessão via fila de arquivos) são a alternativa.
- **Fusion Data MCP é outra coisa.** Esse roda remoto, não exige o Fusion aberto e serve para consultar/gerenciar dados via cloud da Autodesk — pastas, permissões, projetos. Se o seu caso é modelar geometria, é o **MCP local** que você quer.

---

**Autor:** Benevid Felix Silva
