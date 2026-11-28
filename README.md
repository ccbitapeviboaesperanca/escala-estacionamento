# Escala – Irmãos do Estacionamento

App (PWA) com a escala dos irmãos do estacionamento da Congregação Cristã no Brasil.
É um app **separado** dos outros apps: link, dados, senha e cache próprios.
Funciona no celular e no PC, pode ser instalado e funciona sem internet.

## Escalas (abas)
| Aba | Irmãos |
|---|---|
| Quinta – Culto Oficial | MILTON - LEONARDO |
| Sábado – Culto Oficial | CLAUDECI |
| Domingo – Culto Oficial | EDVALDO - LUÍS |

Ao abrir, o app mostra a aba usada por último. Na primeira vez, abre na aba do próximo culto.
Link direto para uma aba: `?escala=quinta`, `?escala=sabado` ou `?escala=domingo`.

## Publicar no GitHub Pages
- Repositório próprio (ex.: `escala-estacionamento`), arquivos na **raiz**.
- Settings → Pages → branch main, pasta / (root).

## Publicar uma atualização
- Substitua os arquivos alterados no GitHub.
- Em `service-worker.js`, aumente a versão: `const CACHE = PREFIXO + '2';` → `'3'`, `'4'`...

## ADM
- Botão **ADM**. Senha inicial: **2580** (trocar em ADM → Trocar senha).
- Dois irmãos no mesmo culto: separe com hífen (MILTON - LEONARDO).
- Sempre clique em **Salvar alterações**.

## Exportar Excel (no ADM)
- **Exportar Excel – [dia]**: só a escala aberta.
- **Exportar Excel – todos os cultos**: aba "Todos os cultos" (Data | Culto | Estacionamento) + uma aba por dia.
- Cada mês começa com um cabeçalho verde-claro (#d1fae5).

## Dados e backup
- Os dados ficam salvos no próprio aparelho. Para levar a outro aparelho: ADM → Exportar JSON e ADM → Importar JSON.
