# Changelog

Todas as mudanças relevantes deste projeto são documentadas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o versionamento segue [Semantic Versioning](https://semver.org/lang/pt-BR/).

## [v2.4.1] - 2026-12-25 (`b638c6e`)

### Alterado
- **MikroTik — Configurações Avançadas:** os controles redundantes `Algoritmo de Alocação` e `Formato das Regras no Script` foram unificados no seletor **Modo de Mapeamento** (`Netmap` | `Intercalado` | `Sequencial`), preservando o mesmo padrão de geração (`mtkMethod` e `mtkRuleMode` ocultos) e reorganizando os 6 controles em uma grade `2 × 3` vertical uniforme.
- Placeholder do campo **Nº de Assinantes** (`#subscriberCount`) atualizado para `Ex: 2548`.

## [v2.4.0] - 2026-12-25 (`b05c3a7`)

### Adicionado
- **Planejador de Nº de Assinantes (`#subscriberCount`)** nas 4 plataformas, com banner `#subscriberRecommendBanner` e botão **Aplicar** (preservando IP base e modo IP inicial único no MikroTik/Linux; opção de range exato ou CIDR no Huawei; meta de portas/cliente `#a10TargetRatio` no A10).
- **Erros acionáveis com botões de 1 clique (`#formErrorActions`)** respeitando `lastEditedField` e alinhamento de rede automático (`formatAlignedCidr`), além de aviso não bloqueante de densidade alta no A10.
- **Botão copiar no card de resumo (`#btnCopySummary`)** e exibição de prefixos CIDR (`formatPoolPrefixes`) em `IPv4 Públicos` / `Bloco Público` e `Assinantes`.

### Alterado
- Validação e recálculo de inputs de texto/número alterados para `blur`, `change` e `Enter` (removido `syncInsideCidrToRatio()` e listener global `input` de `#cgnatForm`).
- Textos de ajuda de `privateSubnet` e `publicSubnet` agora são dinâmicos por fabricante (sem vazamento entre plataformas).
- Card de resumo mais compacto (`lg:col-span-3` / `lg:col-span-9`), reordenado para iniciar com `Plataforma`, `Assinantes` e `IPv4 Públicos` (ou `Bloco Público` no Linux), sem exibir `(disabled=no)` no resumo.
- Terminologia do guia técnico atualizada: título global e card 2 neutros entre fabricantes; card exclusivo MikroTik atualizado para `Endpoint-Independent NAT (Full-Cone / EIM+EIF · RFC 4787)`.

### Performance
- Contagem de redes `/24` em `updateLiveSummary()` otimizada de loop com `Set` para aritmética $O(1)$.
- Removido `lucide.createIcons()` de dentro de `showInlineError()`.

### Corrigido
- Evitada exibição simultânea e conflitante entre `#subscriberRecommendBanner` e `#formErrorBanner`, com ocultamento automático da recomendação quando os campos já correspondem aos valores sugeridos.

## [v2.3.1] - 2026-12-24 (`122585d`)

### Corrigido
- `<title>` de `index.html` atualizado para `CGNAT Map Generator — Fixed-NAT determinístico (RFC 6598)`, removendo a menção obsoleta `(MikroTik & A10)`.
- `README.md` atualizado para refletir os 4 fabricantes suportados (**MikroTik**, **A10**, **Huawei** e **Linux**), removendo a referência antiga à *"Versão 5"*.

## [v2.3.0] - 2026-12-24 (`9c2b0cb`)

### Alterado
- Padronizados os rótulos dos botões de fabricante (`MikroTik`, `A10`, `Huawei`, `Linux`).
- Substituídos os indicadores circulares dos botões de fabricante por ícones SVG inline em `index.html` (100% offline, sem arquivos externos).
- Incorporados os logos vetoriais oficiais do Simple Icons para **MikroTik**, **Huawei** e **Linux**, além de monograma geométrico inline para **A10**.

## [v2.2.0] - 2026-12-24 (`6b3fc1d`)

### Adicionado
- **Linux (`nftables`)**: gerador de regras SNAT determinísticas e controles de interface.

## [v2.1.0] - 2026-12-24 (`6214ca7`)

### Adicionado
- **Huawei Static Mapping** com seletor de fabricante, tema de destaque vermelho (`[data-vendor="huawei"]`), cálculo determinístico e geradores CLI separados para:
  - **VSUP** (`nat static-mapping` + `nat instance` + MQC).
  - **USG6000F** (`inside-ipv4-pool` + `port-block-size ... ip-first` + `nat-policy`).
- Guia técnico colapsável sobre CGNAT, Marco Civil da Internet e referência educacional de EIN (RFC 5780), filtrado dinamicamente pelo fabricante selecionado.

### Alterado
- Rodapé tornado agnóstico a fabricante para acomodar expansão multi-vendor.

## [v2.0.0] - 2026-12-24 (`a4df750`)

### Adicionado
- Exportação de **Consulta HTML 100% offline** (CSP-segura) com busca por IP/porta e URL de origem no rodapé.
- Card lateral fixo de **Resumo do que será gerado** em formato chave-valor, alinhado em altura aos parâmetros principais e com opções avançadas em largura total.
- Banner informativo no cabeçalho do script CLI MikroTik refletindo todas as opções aplicadas.
- Suporte a sintaxe com barra no **RouterOS v7** (`/ip/route/add`, `/ip/firewall/.../add`), mantendo compatibilidade com **RouterOS v6**.
- Alternância de `hw-offload=yes` no FastTrack (emitida apenas no RouterOS v7).
- Validação em tempo real de compatibilidade do CIDR Inside com a capacidade do bloco público (sem truncamento silencioso) e ajuste automático de máscara ao alterar a proporção de clientes por IP público.
- Suporte a bypass de tráfego local via `Addr-List` (`CGNAT_BYPASS` com sugestão RFC 1918) ou prefixo único.
- Crédito de autoria no rodapé.

### Corrigido
- Alinhado o mapeamento determinístico **MikroTik** (`netmap` intercalado hierárquico por chain) com expansão automática de IP inicial único para a capacidade do pool público.
- Posicionado `out-interface` / `out-interface-list` exclusivamente na `chain=srcnat` (padrão `Lista = WAN`, com aspas automáticas).
- Adicionado `disabled=no` explícito nas rotas de `# BLACKHOLE` e removida flag redundante em `action=netmap`.
- Posicionadas as regras `# BYPASS RAW (NOTRACK)` imediatamente após `# BLACKHOLE`, com `src-address` e `dst-address` separados e padrão desativado (`Não`).

### Alterado
- Simplificado o tratamento de bloco público para `Prefixo`, `/32`, `Loopback` (padrão `lo`) e `Não`.
- Controles principais do RouterOS promovidos para a barra visível com segmented buttons.
- Removidas referências internas/terceiros de comentários e revertido experimento de Full-Cone/EIN com sintaxe inválida no RouterOS v7 (mantido apenas como nota educacional).

## [v1.1.0] - 2026-11-12 (`523fd24`)

### Adicionado
- Geradores de script para **MikroTik** e **A10 ACOS** com seletor de plataforma.
- Implementada alocação **A10 ACOS striped fixed-nat**, suporte a múltiplos ranges de pool e geração CLI A10.
- Filtros avançados, busca por `IP:PORT`, chains customizadas, rotas blackhole e maior flexibilidade de CIDR no MikroTik.

### Corrigido
- Ajustes de estabilidade e exibição do aviso de limite de renderização no DOM (`renderLimitNotice`).

## [v1.0.0] - 2026-10-26 (`d1b21ae`)

### Adicionado
- Release inicial do gerador determinístico de mapa CGNAT em arquivo único (`index.html`) pronto para hospedagem direta no GitHub Pages.

### Removido
- Arquivo duplicado `cgnat_map.html`, consolidando a aplicação em `index.html`.
