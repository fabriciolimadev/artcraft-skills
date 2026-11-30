# ArtCraft Skills para Codex

Quatro skills para usar o FigCraft via MCP no Codex. O fluxo principal parte de um frame aberto no FigCraft, usa uma captura como referência e confere a implementação no navegador.

| Skill | Quando usar |
| --- | --- |
| `$artcraft-conexao` | Diagnosticar o MCP e identificar a janela e o documento ativos. |
| `$artcraft-figcraft` | Inspecionar ou editar frames, camadas, componentes e estilos e exportar ativos pelo MCP. |
| `$artcraft-design-to-code` | Implementar um frame no código com meta pixel-perfect e validação no navegador. |
| `$artcraft-revisao-visual` | Comparar uma implementação existente com o frame nas mesmas dimensões e no mesmo estado. |

## Requisitos

- Codex com suporte a Agent Skills.
- FigCraft instalado e MCP `figcraft` configurado no Codex. Para inspeção da janela aberta, use uma sessão MCP conectada ao aplicativo.
- O auxiliar de diagnóstico incluído usa Python 3.11 ou posterior no Windows. O fluxo normal usa o MCP diretamente.

## Configurar o MCP no Windows

Se sua janela já aparece em `figcraft.inspect_ui`, siga para a instalação das skills. Caso precise configurar, ajuste os caminhos dos executáveis para a sua instalação e escolha uma pasta dedicada aos projetos. Use a mesma porta nas duas linhas.

```powershell
$figCraftExe = 'C:\caminho\para\figcraft.exe'
$figCraftCli = 'C:\caminho\para\figcraft-cli.exe'
$figCraftProject = 'C:\caminho\para\projetos-figcraft'
New-Item -ItemType Directory -Force -Path $figCraftProject | Out-Null
& $figCraftExe --control 7991 --automation-read-root $figCraftProject --automation-write-root $figCraftProject
```

Em outro terminal, com o aplicativo aberto:

```powershell
$figCraftCli = 'C:\caminho\para\figcraft-cli.exe'
codex mcp add figcraft -- $figCraftCli mcp --attach 7991
```

Inicie uma nova sessão do Codex para carregar a configuração. No FigCraft, abra um projeto na pasta escolhida. A skill de conexão confirma se o MCP reconhece a janela.

## Instalar as skills

Baixe ou clone o repositório. Abra um terminal na raiz desta cópia e copie as quatro pastas completas para o catálogo de skills do Codex.

```powershell
$skillsDir = Join-Path $env:USERPROFILE '.agents\skills'
$skillNames = @(
    'artcraft-conexao'
    'artcraft-figcraft'
    'artcraft-design-to-code'
    'artcraft-revisao-visual'
)
foreach ($skillName in $skillNames) {
    if (Test-Path -LiteralPath (Join-Path $skillsDir $skillName)) {
        throw "Já existe uma skill chamada $skillName. Revise a versão instalada antes de substituí-la."
    }
}
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
foreach ($skillName in $skillNames) {
    Copy-Item -LiteralPath $skillName -Destination (Join-Path $skillsDir $skillName) -Recurse
}
```

## Usar

Abra seu projeto no FigCraft e, no Codex, abra o repositório onde o layout será implementado. Anexe uma captura se ela ajudar a identificar o frame.

> Use `$artcraft-design-to-code` para implementar na rota `/cadastro` o layout da captura, consultando o frame aberto no FigCraft. Reaproveite os componentes do projeto e confira a fidelidade pixel a pixel no navegador.

Para validar uma rota já implementada, use `$artcraft-revisao-visual` e indique a rota, o frame e os estados que deseja comparar. A verificação pixel-perfect vale para as dimensões e os estados comparados.

Projeto independente para uso com FigCraft e Codex.
