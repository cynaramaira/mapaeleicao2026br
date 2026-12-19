# Mapa das Eleições Presidenciais 2026 (Comparativo 2º Turno vs. 1º Turno)

Infográfico interativo desenvolvido por **Cynara Maíra** com auxílio de inteligência artificial para o portal **jamildo.com**.

![Prévia de Mapa das Eleições Presidenciais 2026 (Comparativo 2º Turno vs. 1º Turno)](./preview.png)

## Para que serve
Mapeia o resultado da disputa presidencial de 2026 em todos os municípios brasileiros, destacando viradas municipais, crescimento percentual entre os turnos e desempenho por região.

## O que o leitor encontra e consegue fazer
Exibe um mapa vetorial clicável de todos os municípios do Brasil com botões de zoom (`+`, `-`, reset), modo claro/escuro, busca por município e seletores de região e estado (UF). O leitor pode alternar entre quatro camadas (`2º Turno (Final)`, `1º Turno`, `Viradas` e `Variação / Swing`) e consultar o painel lateral com placar nacional, cidades que viraram de lado e maiores vantagens regionais.

## Acesso online
- **Visualização interativa (GitHub Pages):** https://cynaramaira.github.io/mapaeleicao2026br/

## Onde foi usado no jamildo.com
- [Onde Lula e Flávio Bolsonaro ganharam em cada estado do Brasil? Veja mapa com voto de cada município](https://jamildo.com/politica/onde-lula-e-flavio-bolsonaro-ganharam-em-cada-estado-do-brasil-veja-mapa-com-voto-de-cada-municipio.html) (2026-10-26)

## Como funciona por baixo dos panos
Front-end estático (`index.html`, `brasilmunicipios.svg`, `mapa_svg.js` e `dados.js`) alimentado por `dados_eleicoes.json`, renderizando todo o mapa municipal direto no navegador sem backend.

- **Tecnologias detectadas:** HTML5, CSS3 e JavaScript puro.
- **Arquivos principais:** `brasilmunicipios.svg`, `dados.js`, `dados_eleicoes.json`, `index.html`, `mapa_svg.js`.

## Fonte dos dados
- Tribunal Superior Eleitoral (TSE), eleições presidenciais de 2026.

---

> **Nota de transparência e automação:** O código deste repositório foi desenvolvido com auxílio de inteligência artificial como apoio à produção jornalística. Este `README.md` (incluindo a captura da prévia visual e o cruzamento com as matérias publicadas) foi gerado e padronizado de forma automatizada com o **Antigravity** a partir da leitura dos arquivos reais do repositório.
