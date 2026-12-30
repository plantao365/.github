# Política de Segurança

Obrigado por ajudar a manter o Plantão365 e seus plugins seguros. Esta política vale para todos os repositórios da organização [plantao365](https://github.com/plantao365) que não tenham uma própria.

## Como relatar uma vulnerabilidade

**Não abra uma issue pública** para falhas de segurança. Relate em modo privado:

- Abra a aba **Security** do repositório afetado e clique em **"Report a vulnerability"** (GitHub Security Advisories). O relato é privado, visível apenas aos mantenedores.

No relato, inclua quando possível:

- descrição da falha e impacto;
- passos para reproduzir (prova de conceito), se houver;
- versão, release ou commit afetado;
- configuração relevante (ambiente, plugin, escopo de permissões).

## Prazo de resposta

- Confirmação de recebimento: até **3 dias úteis**.
- Avaliação inicial e classificação de severidade (CVSS): até **7 dias úteis**.
- Mantemos quem relatou informado sobre a correção e a data prevista.

## Divulgação coordenada

- O detalhe da falha fica no **advisory privado (GHSA)** até a correção ser publicada.
- Publicamos a correção numa nova versão (os repositórios usam versionamento semântico via semantic-release) e então **publicamos o advisory**, com crédito a quem relatou, se desejar.
- Pedimos que a falha não seja divulgada publicamente antes da publicação do advisory.

## Versões suportadas

Correções de segurança são aplicadas sobre a **última versão publicada** de cada repositório. Atualize para a release mais recente antes de relatar.

## Escopo

Esta política cobre as vulnerabilidades no código dos repositórios da organização (core e plugins). Problemas em dependências de terceiros devem ser relatados ao projeto correspondente; se afetarem o Plantão365, avise-nos pelo canal acima.
