# DQ Digital

Serviços digitais do Departamento de Química da UFPR, publicados em <https://dqufpr.github.io/>. É uma iniciativa da Representação Discente 2022-2023 do PPGQ/UFPR, desenvolvida por [Floriatan Santos Costa](https://floriatan.com.br/?utm_source=github&utm_medium=referral&utm_campaign=dq-digital&utm_content=readme).

## O sistema

- **Portal** (`/`): página inicial, informações sobre o projeto e formulário de contato.
- **Mapa Digital** (`/mapa/`): planta interativa do prédio, com busca de salas, pessoas, laboratórios e serviços, compartilhamento de locais e impressão.

O site é estático (HTML, CSS e JavaScript, sem framework), publicado pelo GitHub Pages, com tema claro e escuro e layout para celular, tablet e computador.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| raiz | Páginas do portal |
| `css/`, `js/`, `img/`, `fonts/` | Base visual compartilhada |
| `mapa/` | Mapa Digital |
| `docs/` | Documentação |
| `testes/` | Rascunhos de páginas futuras (não publicados) |

Os dados do mapa vêm de uma planilha mantida, junto com o gerador, em um repositório privado. O formulário de contato e a avaliação do mapa usam o Google Apps Script.

## Documentação

- [Mapa Digital](docs/MAPA.md)
- [Guia de estilos](docs/GUIA-DE-ESTILOS.md) (versão ao vivo em [`/design`](https://dqufpr.github.io/design))
- [Histórico de mudanças](CHANGELOG.md) e [histórico do mapa](docs/MAPA-CHANGELOG.md)
- [Pendências](PENDENCIAS.md)

## Rodar localmente

```bash
python -m http.server 8000
```

Abra <http://localhost:8000>.

## Licença

[MIT](LICENSE): uso, cópia e modificação livres, mantendo o aviso de autoria.

A licença não abrange a fonte Roboto ([SIL OFL 1.1](fonts/License.txt)), os ícones do Lucide e do Feather ([ISC e MIT](img/icons/LICENSE.txt)), as marcas de terceiros (UFPR, logotipo do Departamento de Química, WhatsApp e Instagram).

Os nomes, links do Lattes e e-mails institucionais exibidos no mapa são informações públicas de servidores, também divulgadas em páginas do departamento.
