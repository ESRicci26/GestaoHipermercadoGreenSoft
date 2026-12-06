# GestaoHipermercadoGreenSoft

Sistema web de **gestão de hipermercados** (cadastros, controle de estoque, vendas e pagamentos simulados).

- **Java 21**, **Maven**, **Spring Boot 3.3**, **Spring JDBC (`JdbcTemplate`)**, **PostgreSQL**
- Frontend **Thymeleaf** + Bootstrap 5 (layout responsivo, menu retrátil no celular)
- **Sem Lombok**, sem Java `enum` (valores fixos ficam em tabelas do banco)
- Pacote raiz: `br.com.javaricci` · Todo o código, textos e telas em português

---

## 1. Como executar

### Pré-requisitos
JDK 21, Maven 3.9+, PostgreSQL 14+ (ou Docker).

### Banco de dados
```bash
psql -U postgres -f banco/01_criar_banco.sql
psql -U postgres -d gestaohipermercadogreensoft -f banco/02_criar_tabelas.sql
psql -U postgres -d gestaohipermercadogreensoft -f banco/03_dados_iniciais.sql
```
Alternativa com Docker: `docker compose up -d` (cria o banco e executa os scripts 02 e 03).

**Se utilizar o DUMP que está na pasta banco "gestaohipermercadogreensoft.sql" não precisa executar os script acima, exceto a criação do database.**

### Aplicação
```bash
export BD_USUARIO=postgres BD_SENHA=postgres   # opcional (padrão: postgres/postgres)
mvn spring-boot:run
```
Acesse **http://localhost:8080**. Testes: `mvn test` (testam as estratégias de pagamento, sem banco).

---

## 2. Arquitetura (Clean Architecture / Hexagonal)

```
br.com.javaricci
├── dominio                  <- núcleo: não depende de Spring Web nem de JDBC
│   ├── modelo               entidades (POJOs sem Lombok) e visões de leitura
│   ├── repositorio          PORTAS (interfaces) de saída
│   ├── excecao              RegraNegocioExcecao
│   └── CodigosSistema       chaves de busca das tabelas de apoio (substitui enums)
├── aplicacao                <- casos de uso
│   ├── servico              regras de negócio (cadastros, vendas, compras, estoque)
│   ├── pagamento            Strategy + Factory dos pagamentos simulados
│   ├── evento               Observer (baixa/estorno de estoque)
│   └── dto                  objetos de transferência
├── infraestrutura
│   └── persistencia         ADAPTADORES JDBC (JdbcTemplate) das portas
└── apresentacao             <- adaptadores de entrada
    ├── controlador          controllers Spring MVC
    └── visao                metadados de formulário, formatadores, montadores
```
Regra de dependência: `apresentacao → aplicacao → dominio ← infraestrutura`.

### Padrões de projeto utilizados
| Padrão | Onde |
|---|---|
| **Strategy** | `EstrategiaPagamento` + `PagamentoPix/Debito/Credito/Dinheiro/ValeAlimentacao` |
| **Factory** | `FabricaEstrategiaPagamento` escolhe a estratégia pelo código da forma de pagamento |
| **Observer** | `VendaPagaEvento` / `VendaEstornadaEvento` → `EstoqueVendaOuvinte` |
| **Template Method** | `RepositorioJdbcBase`, `ServicoCadastroBase`, `CadastroControladorBase` |
| **Repository / Ports & Adapters** | `RepositorioCrud` e `*Repositorio` (domínio) × `*RepositorioJdbc` (infra) |
| **Facade** | `VendaServico` orquestra venda, pagamento, estoque e eventos |
| **DTO / Value Object** | `SolicitacaoDocumento`, `ItemSolicitado`, `ResultadoProcessamento`, records |
| **Singleton / Injeção de Dependência** | Beans Spring |
| **Metadata-driven UI** | `CampoFormulario` gera listas e formulários genéricos |

### SOLID
- **S**: cada classe tem uma responsabilidade (repositório persiste, serviço decide, controlador traduz HTTP).
- **O**: nova forma de pagamento = nova classe `EstrategiaPagamento`, sem alterar código existente.
- **L**: todos os repositórios/serviços especializados substituem suas bases.
- **I**: portas pequenas e específicas (`EstoqueRepositorio`, `PainelRepositorio`...).
- **D**: serviços dependem de interfaces do domínio, nunca de JDBC.

Cada repositório possui métodos **separados** `inserir`, `atualizar`, `excluir` e `listar` (mais `buscarPorId`).

---

## 3. Modelo de dados (PostgreSQL)

**Tabelas de apoio (substituem enums):** `unidade_medida`, `forma_pagamento`, `status_venda`, `status_pagamento`, `status_compra`, `tipo_movimentacao`.
**Cadastros:** `categoria`, `fornecedor`, `cargo`, `funcionario`, `cliente`, `produto`.
**Operações:** `estoque`, `movimentacao_estoque`, `venda`, `item_venda`, `pagamento`, `compra`, `item_compra`.

Scripts em `banco/`. Chaves estrangeiras, `CHECK`s (preços, quantidades, sinais) e índices já incluídos.

---

## 4. Regras de negócio principais

1. **Só se vende o que existe em estoque**: ao abrir a venda (e novamente no pagamento) valida-se o saldo.
2. **A baixa do estoque só ocorre após venda confirmada e pagamento aprovado**: `VendaServico.pagar` → processador simulado → aprovado → venda `PAGA` → evento → `EstoqueVendaOuvinte` registra `SAIDA_VENDA` (mesma transação).
3. **Pagamento recusado** não baixa estoque; a venda continua `ABERTA` e aceita nova tentativa.
4. **Cancelar venda paga** estorna o pagamento (`ESTORNADO`) e devolve os itens (`ESTORNO_VENDA`).
5. **Todo saldo muda via movimentação** (livro-razão com saldo anterior/posterior). Tipos "de sistema" (`permite_manual = false`) não aceitam lançamento manual.
6. **Compras** só dão entrada no estoque ao *confirmar o recebimento*.
7. Exclusão de registros em uso é bloqueada com mensagem amigável (integridade referencial).

### Pagamentos simulados
| Forma | Regra da simulação |
|---|---|
| PIX | Sempre aprovado (gera código de autorização fictício) |
| Débito | Recusa acima de R$ 5.000,00 |
| Crédito | 1 a 12 parcelas, parcela mínima R$ 5,00, recusa acima de R$ 20.000,00 |
| Dinheiro | Exige valor recebido ≥ total; calcula o troco |
| Vale-Alimentação | Recusa acima de R$ 1.500,00 |

---

## 5. Telas e rotas

| Rota | Tela |
|---|---|
| `/` | Painel (indicadores e alertas de reposição) |
| `/vendas`, `/vendas/nova`, `/vendas/{id}` | Vendas, PDV, detalhe e pagamento |
| `/pagamentos` | Histórico de pagamentos |
| `/estoque`, `/estoque/movimentacoes`, `/estoque/movimentacoes/nova` | Posição, histórico e lançamento manual |
| `/compras`, `/compras/nova`, `/compras/{id}` | Compras de reposição |
| `/produtos` `/categorias` `/unidades-medida` `/fornecedores` `/clientes` `/funcionarios` `/cargos` | Cadastros |
| `/formas-pagamento` `/status-venda` `/status-pagamento` `/status-compra` `/tipos-movimentacao` | Tabelas de apoio |

Os cadastros usam telas genéricas (`cadastro/lista.html` e `cadastro/formulario.html`) alimentadas por metadados.

---

## 6. Observações técnicas
- `spring.web.locale=en_US` é usado **apenas** para o binding dos inputs HTML (ponto decimal, data ISO); a exibição é em pt-BR.
- Bootstrap é carregado via CDN (precisa de internet no navegador).
- Não há autenticação (escopo do projeto); pode ser adicionada com Spring Security sem afetar o domínio.
- Para adicionar uma nova forma de pagamento: criar a classe `@Component` que implementa `EstrategiaPagamento` e cadastrar a forma com o mesmo código na tela *Formas de pagamento*.
