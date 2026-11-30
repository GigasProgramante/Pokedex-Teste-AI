# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Visão geral do projeto

Pokedex-Teste-AI é um experimento para ver até onde dá para ir desenvolvendo uma Pokédex usando o máximo possível de inteligência artificial e, depois, criar um fluxo automatizado de desenvolvimento e manutenção.

## Stack

Aplicação web Laravel 13 (PHP 8.3+) na raiz do repositório, com banco SQLite (`database/database.sqlite`, ignorado pelo git). Frontend padrão do Laravel: Blade + Vite + Tailwind 4. Por enquanto é só o esqueleto; as funcionalidades da Pokédex ainda serão especificadas.

Sessão, cache e fila usam o driver `database` (tabelas criadas pelas migrations padrão), então as migrations precisam rodar antes de subir a aplicação ou os testes de feature que tocam nesses recursos.

## Comandos

```bash
composer setup                      # instala dependências, cria .env, gera chave, migra e builda o front
touch database/database.sqlite && php artisan migrate   # preparar banco manualmente
php artisan serve                   # servidor local (http://127.0.0.1:8000)
composer dev                        # servidor + vite em modo dev
php artisan test                    # todos os testes (PHPUnit)
php artisan test --filter=NomeDoTeste   # um único teste
vendor/bin/pint                     # formata o código (vendor/bin/pint --test só verifica)
npm install && npm run build        # build do frontend
```

Os testes usam SQLite em memória (`phpunit.xml`). O CI (`.github/workflows/ci.yml`) roda Pint e os testes em cada PR; é a validação exigida antes do merge.

## Fluxo de PR

O repositório tem auto-merge habilitado. O dono do projeto autoriza: sempre que as modificações estiverem validadas (build, lint e testes passando, quando existirem), abra o PR para a `main` sem perguntar e ative o auto-merge (`gh api -X PUT repos/GigasProgramante/Pokedex-Teste-AI/pulls/{n}/ccr/auto_merge -f merge_method=squash`). Não faça merge de mudanças não validadas.

## Memória de longo prazo (Notion Memory)

O dono do projeto autoriza o uso do Notion Memory (conector Notion) como memória de longo prazo deste projeto, incluindo guardar, atualizar e apagar memórias sem pedir confirmação a cada vez, seguindo os critérios abaixo. Leia `notion://docs/memory` (via `notion-fetch`) antes do primeiro uso na sessão.

**Acessar:** no início de cada tarefa, chame `notion-fetch` com `id: "memory"` e use `notion-memory-search` para buscar o que for relevante à tarefa (ex.: "Pokedex", decisões, preferências). Quando uma memória influenciar a resposta, cite o link dela. Se memória e repositório divergirem, o repositório vale para fatos de código; a memória mais recente e específica vale para decisões e preferências.

**Guardar** (com `notion-create-pages`, `parent: "memory"` e a propriedade `Type`) só o que for importante e duradouro, e que não esteja no repositório:
- decisões de arquitetura/produto e o motivo delas (`Work`);
- preferências e correções do dono do projeto sobre como trabalhar (`Preference`);
- restrições, prazos, onde as coisas ficam, contas e serviços usados (`Work`), com data quando puderem ficar desatualizados;
- lições aprendidas que evitem repetir erros (`Notes`).

Não guarde: progresso temporário, código copiado, o que já está no git/CLAUDE.md, suposições, segredos (tokens, senhas, chaves).

Antes de criar, busque: cada memória cobre um assunto. Atualize a existente (`notion-update-page`) em vez de duplicar. Título = assunto, não o fato. A memória principal deste projeto é "Projeto Pokedex-Teste-AI".

**Apagar/corrigir:** quando uma memória ficar obsoleta, for substituída por decisão nova ou o dono pedir para esquecer, remova o trecho (`notion-update-page`) ou a página inteira (`notion-delete-pages`) se ela toda for sobre isso. Não substitua uma decisão nova por uma antiga.

Ao final de uma tarefa que gerou algo digno de memória, salve e informe ao usuário o que foi salvo, atualizado ou apagado, com o link.

## Idioma

O README e a descrição do projeto estão em português. Mantenha a documentação e a comunicação com o usuário em português, a menos que ele peça outra coisa.
