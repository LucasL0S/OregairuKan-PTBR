# OregairuKan — Tradução pt-BR

Mod de tradução para a versão **PC 0.1.2** de OregairuKan (Ren’Py 8.6.2).

## Baixar e instalar

1. Na página do repositório, clique em **Code → Download ZIP**.
2. Extraia o arquivo baixado.
3. Copie a pasta `game` que veio no ZIP para a pasta principal do jogo, ao lado de `OregairuKan.exe`. Aceite a mesclagem das pastas.
4. Copie `OregairuKan-PTBR.bat` para essa mesma pasta.
5. Abra `OregairuKan-PTBR.bat` para iniciar o jogo em português.

O `.bat` define `RENPY_LANGUAGE=portuguese`, então também funciona com preferências antigas. Quem preferir pode abrir `OregairuKan.exe`; em perfis novos, o mod define português como idioma padrão. O primeiro início pode levar um pouco mais de tempo enquanto o Ren’Py compila os arquivos da tradução.

## O que está incluído

- Falas e strings de interface em português brasileiro, organizadas nos arquivos `.rpy` do Ren’Py.
- IDs dos diálogos e comandos de voz preservados.
- Atalho `OregairuKan-PTBR.bat` para abrir em português.
- Nenhum asset original do jogo; é necessário ter a cópia do jogo para PC versão 0.1.2.

## Compatibilidade e revisão

Esta versão foi validada com o Ren’Py 8.6.2 e o jogo 0.1.2. Ela traduz 14.393 blocos de fala e inclui 654 entradas de strings da interface. O texto foi traduzido automaticamente a partir da versão inglesa e ainda pode precisar de revisão editorial de tom, nomes próprios e expressões.

## Remover

Feche o jogo e apague `game/tl/portuguese/`, `game/zz_ptbr_language.rpy`, `game/zz_ptbr_language.rpyc` e `OregairuKan-PTBR.bat`. Os saves não precisam ser removidos.

## Ajudar na revisão

Edite os arquivos `.rpy` dentro de `game/tl/portuguese/`, mantendo os identificadores `translate portuguese ...` e as tags Ren’Py como `{i}`, `{/i}` e `[variavel]`. Pull requests com correções de linguagem são bem-vindos.

