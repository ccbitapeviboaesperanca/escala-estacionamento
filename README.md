# Escala – Irmãos do Estacionamento

App (PWA) com a escala dos irmãos do estacionamento da Congregação Cristã no Brasil.
É um app **separado** do app dos Auxiliares da Porta: link, dados, senha e cache próprios.
Funciona no celular e no PC, pode ser instalado e funciona sem internet.

## Escalas
| Aba | Como funciona |
|---|---|
| Todos os cultos | Quinta, sábado e domingo do mês juntos, em ordem de data (igual à planilha) |
| Quinta – Culto Oficial | MILTON - LEONARDO |
| Sábado – Culto Oficial | CLAUDECI |
| Domingo – Culto Oficial | EDVALDO - LUÍS |

Os mesmos irmãos em todos os cultos de cada dia. Para fazer rodízio, use o ADM.

## Publicar no GitHub Pages
- Crie um **repositório novo** (ex.: `escala-estacionamento`). Não coloque dentro do repositório da Porta.
- Envie todos os arquivos para a **raiz** do repositório.
- Settings → Pages → branch main, pasta / (root).
- Envie o link só para os irmãos do estacionamento.

## Publicar uma atualização
- Substitua os arquivos alterados no GitHub.
- Em `service-worker.js`, aumente a versão: `const CACHE = PREFIXO + '1';` → `'2'`, `'3'`...

## ADM
- Botão **ADM**. Senha inicial: **2580** (trocar em ADM → Trocar senha).
- Abra a aba Quinta, Sábado ou Domingo para editar os irmãos.
- Dois irmãos no mesmo culto: separe com hífen (MILTON - LEONARDO).
- Sempre clique em **Salvar alterações**.
- A senha só evita alterações por engano; não é proteção de segurança.

## Exportar Excel
- **Exportar Excel – todos os cultos**: aba "Todos os cultos" (Data | Culto | Estacionamento) + uma aba por dia.
- **Exportar Excel – [dia]**: só a escala aberta.
- Cada mês começa com um cabeçalho verde-claro (#d1fae5).

## Dados e backup
- Os dados ficam salvos no próprio aparelho. Para levar a outro aparelho: ADM → Exportar JSON e ADM → Importar JSON.
- O app recusa o JSON do app da Porta, para não misturar as escalas.
