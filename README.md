# CGNAT Map Generator (Fixed-NAT)

Gerador web single-file de mapeamento determinístico de portas CGNAT (Fixed-NAT) em conformidade com a **RFC 6598**, voltado para operação de redes ISP e engenharia de borda.

- **Acesso online (GitHub Pages):** https://thglex.github.io/cgnat-map/
- **Histórico de versões:** consulte o [CHANGELOG.md](CHANGELOG.md) (tags SemVer `v1.0.0` – `v2.4.1`).

## Fabricantes Suportados

- **MikroTik (RouterOS v6 / v7):**
  - Mapeamento determinístico `netmap` intercalado hierárquico (`chain=srcnat` → chains `CGNAT_<seq>`).
  - Sintaxe com barra (`/ip/route/add`, `/ip/firewall/.../add`) para RouterOS v7 e legado para v6.
  - Proporção padrão `1:32` (`2.016` portas com porta inicial `1024`), com expansão automática de IP inicial único e validação em tempo real de compatibilidade do CIDR Inside.
  - `out-interface` / `out-interface-list` aplicados exclusivamente na `chain=srcnat` (padrão **Qualquer interface**, sem `out-interface-list` nos jumps; ao selecionar **Lista**, preenche `WAN` como recomendação editável com aspas automáticas).
  - FastTrack opcional com alternância `hw-offload=yes` (emitida apenas no RouterOS v7).
  - Tratamento do bloco público (`Prefixo`, `/32`, `Loopback` com padrão `lo`, ou `Não`) com `disabled=no` explícito em rotas `# BLACKHOLE`.
  - Bypass de tráfego local ativo por padrão via `Addr-List` (`own_servers_list`, lista vazia com exemplo de prefixos) gerando `action=accept` em `chain=srcnat` antes dos jumps; `notrack` bidirecional em `/ip/firewall/raw` é opção separada desligada por padrão, com aviso de impacto em recursos dependentes de estado (conntrack).
- **A10 (ACOS):**
  - Alocação *striped fixed-nat* determinística, múltiplos ranges de pool e geração CLI ACOS.
- **Huawei (VRP):**
  - Cálculo determinístico de *Static Mapping* com geradores CLI separados para **VSUP** (`nat static-mapping`, `nat instance`, MQC) e **USG6000F** (`inside-ipv4-pool`, `port-block-size ... ip-first`, `nat-policy`).
- **Linux (`nftables`):**
  - Geração de regras SNAT determinísticas e controles de interface.

## Recursos Gerais

- **Planejador de assinantes e validação assistida:** campo **Nº de Assinantes** com recomendação de CIDRs (aplicação em 1 clique), avisos acionáveis que preservam o IP base informado e validação em `blur`/`change`.
- **Presets JSON versionados:** exportação e importação de arquivo `.json` restaurando plataforma, campos e checkboxes, com validação ao carregar e tolerância a campos desconhecidos.
- **Resumo ao vivo:** painel lateral compacto em formato chave-valor com prefixos CIDR, ordem priorizada (`Plataforma`, `Assinantes`, `IPv4 Públicos`) e botão para copiar o resumo.
- **Consulta HTML offline:** exportação de relatório 100% offline (CSP-seguro) com busca por IP/porta.
- **Busca, filtros e exportação:** busca por `IP:PORTA`, filtros por coluna e exportação CSV.
- **Guia técnico integrado:** documentação colapsável neutra sobre CGNAT e Marco Civil da Internet, com boas práticas filtradas pelo fabricante selecionado (incluindo referência de Endpoint-Independent NAT / Full-Cone · RFC 4787 no MikroTik).
- **Zero build / Offline:** aplicação contida em `index.html`, com ícones SVG inline e temas claro/escuro.
