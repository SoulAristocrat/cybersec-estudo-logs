# cybersec-estudo-logs
## WIP !!! 😛

Anotacoes e registro de progresso dos meus estudos em Linux, redes e ciberseguranca.
Faco isso em paralelo ao curso de Desenvolvimento de Sistemas (SENAI) como forma de testar a area na pratica.

Este repositorio nao tem senhas, flags ou passo a passo de resolucao dos desafios. A ideia aqui e registrar apenas o que eu entendi.

## Progresso atual

- **OverTheWire: Bandit** - atualmente na fase 12 / 36 (em andamento)
- **TryHackMe** - Planejo começar depois de terminar o Bandit do OverTheWire
- **Scripts (Bash / Python)** - em breve

## O que aprendi ate agora

### SSH e acesso remoto
- Conectar em portas diferentes da padrao (`22`) usando `ssh -p <porta> usuario@host`.
- O SSH nao exibe a senha enquanto ela e digitada por questao de seguranca.
- A diferenca entre entrar em um servidor Linux (Bash, senha local) e Windows (CMD/PowerShell, conta local ou Microsoft — PIN nao funciona).

### Terminal Linux
- Navegacao e leitura basica: `ls`, `cd`, `cat`, `file`.
- Flags do `ls`: `-l` para listar em formato detalhado e `-a` para mostrar arquivos ocultos (iniciados por `.`).
- Ler arquivos com nomes problemáticos: usar `./` antes de hifens iniciais e aspas duplas (ou `\`) para nomes com espacos.
- Uso de `Tab` para autocompletar nomes e evitar erros de digitacao.
- Uso do curinga `*` para aplicar comandos em varios arquivos de uma vez (ex: `file ./*`).
- Busca recursiva com `find`, filtrando por tipo (`-type f`) e tamanho exato em bytes (`-size 1033c`).
- Controle de processos: `Ctrl+C` encerra o comando; `Ctrl+Z` apenas pausa e joga para segundo plano.

## Estrutura do repo ( atual e futura )

- `README.md` - visao geral e progresso
- `linux/` - anotacoes de comandos (a criar)
- `scripts/` - futuros scripts de automacao para labs autorizados (a criar)
