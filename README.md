# ChiriLingo — v0.2.5 beta

**Tradutor de diálogos em tempo real, não oficial, para um port web compatível de Kingdom Hearts Union χ / Dark Road.** O addon detecta texto na memória WebAssembly do port e exibe uma legenda separada; não substitui a legenda original. Não inclui o jogo, seus recursos, nem instruções para obtê-lo ou instalá-lo. O usuário fornece um port compatível já existente. Sem associação com Square Enix ou Disney.

## 1. Requisitos e inicialização

- Linux: **CPython 3.13 ou 3.14 atualizado**, conforme o ZIP escolhido (`linux.zip` para 3.13; `linux-py314.zip` para 3.14). Windows 10/11 x64: runtime Python 3.13 privado, preparado automaticamente no primeiro início (sem Python global, venv ou pip). Navegador compatível com o port; Firefox/Gecko e Chromium são as referências. O runtime portátil foi validado em Windows x64 com Zen. O backend foi validado em Python 3.14 no Linux; cada ZIP exige o interpretador correspondente.
- Extraia o ZIP da sua plataforma em uma pasta gravável que possa manter. Linux: abra um terminal nessa pasta e execute `sh start-linux.sh`. Windows: dê dois cliques em `start-windows.cmd`. Na primeira execução, o launcher usa o ZIP oficial do Python Embedded em `_CommonRedist`, se incluído, ou baixa esse arquivo de python.org, verifica o SHA-256 fixado e extrai em `_runtime`. Não altera PATH nem instala Python global. O download requer internet; a preparação usa o PowerShell do Windows internamente. Não execute como administrador. O arquivo oficial inclui a licença do runtime.
- Na primeira execução, indique a pasta do **port compatível que você já possui**. O addon verifica `index.html`, `Content` e a assinatura SHA-256 do Worker suportado; não altera os originais. Autorize ou recuse Google online quando solicitado. A escolha e o caminho são lembrados. A próxima execução abre o navegador padrão automaticamente em `http://127.0.0.1:8765/`.
- Mantenha o terminal aberto enquanto usa o addon. Encerre com Ctrl+C. Use sempre a mesma origem HTTP e perfil de navegador para preservar o armazenamento original do jogo. Não execute duas instâncias compartilhando os mesmos dados.
- O carregamento dos recursos continua sob responsabilidade do port. O addon não instala o jogo nem automatiza seleção remota de arquivos. Se a assinatura não coincidir, a build é interrompida.

### Opções do launcher

| Opção | Efeito |
|---|---|
| `--game CAMINHO` | Selecionar um port existente pelo caminho |
| `--change-game` | Solicitar outra pasta |
| `--local-only` | Desabilitar provedores online nesta sessão |
| `--configure-google` | Alterar a autorização do Google |
| `--no-ocr` | Impede a disponibilização do OCR nesta sessão |
| `--no-open` | Não abrir o navegador automaticamente |
| `--help` | Listar opções |

Passe as opções ao script de inicialização. No Windows, use o Prompt de Comando com `start-windows.cmd --help`. No Linux, `sh start-linux.sh --help`.

## 2. Interface e campos

### Menu principal

| Controle | O que faz |
|---|---|
| Pausar / iniciar captura | A captura inicia automaticamente quando o Worker está pronto e as preferências foram carregadas. Pode ser pausada sem interromper o jogo. |
| Legenda ligada / desligada | Exibe ou oculta o overlay sem parar o detector ou o tradutor. Atalho `Alt+L`. |
| Configurações | Abre ou fecha os grupos de opções. |
| Motor de tradução | Seleciona Chromium local, Google online ou DeepL. Motores disponíveis são ativados automaticamente. |
| Ativar tradutor | Usado quando o modelo Chromium exige ação para baixar ou preparar, ou para repetir uma inicialização que falhou. |
| Estado | Indica espera, captura ativa/pausada e estado do motor. Contadores são exibidos em modo desenvolvedor. |
| Recolher / Abrir | Minimiza ou expande o painel sem parar captura. |

### Provedores

- **Chromium local:** modelo inglês → português genérico, sem chave, offline após preparação. O navegador pode exigir clique para baixar o modelo. Disponibilidade depende do navegador e do contexto seguro.
- **Google online (experimental):** sem chave; requer autorização no launcher. Usa integração não oficial, sujeita a limites e mudanças. Envia as falas ao Google apenas quando esse motor é utilizado.
- **DeepL:** selecione-o para revelar `DeepL API Key`, `Validar e ativar DeepL` e `Remover chave da sessão`. Use sua própria chave Free/Pro. A chave informada pela interface fica em memória do backend durante a sessão. Para uso avançado, é possível fornecer um arquivo local conforme abaixo. A edição/uso do DeepL está bloqueada no modo LAN HTTP. Não coloque a chave em logs, glossário ou Git. Diálogos são enviados ao DeepL quando ele é utilizado.
- Ordem: substituições manuais de frase, traduções revisadas compatíveis com o glossário, cache e motor selecionado. Não há fallback silencioso para outro provedor online. Idioma fixo nesta beta: inglês → português; DeepL usa PT-BR; Google e Chromium usam `pt` genérico.

### DeepL: chave persistente (opcional)

Com o addon encerrado, crie `data/deepl.key` dentro da instalação e coloque somente sua chave pessoal em uma linha (UTF-8, sem aspas). No Windows, confirme que o nome não termina em `.txt`. No Linux, restrinja a leitura com `chmod 600 data/deepl.key`. Na próxima abertura, selecione DeepL; o arquivo é lido apenas pelo backend local. A variável `KHUX_DEEPL_KEY`, quando definida, tem prioridade.

A opção continua desativada enquanto não existir um arquivo ou variável de ambiente. O arquivo é texto simples: não compartilhe a pasta `data/` nem a inclua em backups públicos. O addon não grava nem exibe a chave. Remover a chave pela interface afeta apenas a sessão; apague o arquivo (e a variável, se usada) para desativar a persistência. Chaves inválidas no arquivo são ignoradas com aviso no terminal. O modo `--local-only` e a LAN continuam sem DeepL.

### OCR auxiliar e tradução contextual

- **OCR auxiliar local (experimental): desligado por padrão a cada carregamento da página.** Para ativar, instale Tesseract com dados de idioma `eng`, acessível pelo PATH, e marque a opção em Configurações → Captura e diagnóstico. No Arch: `sudo pacman -S --needed tesseract tesseract-data-eng`. No Windows, instale uma distribuição confiável do Tesseract e adicione seu diretório ao PATH. Confira com `tesseract --list-langs`. O addon funciona sem Tesseract; não baixa nem instala o motor automaticamente. O OCR tenta confirmar candidatos da memória com um quadro do canvas, não traduz diretamente o texto reconhecido. Imagens são processadas no host local, sem gravação em disco ou envio a provedores. Não funciona pela LAN. Pode falhar em menus, transições ou textos estilizados.
- **Contexto das falas anteriores (experimental): ligado por padrão.** DeepL recebe o contexto pela API; Google e Chromium tentam traduzir fragmentos relacionados e separar a fala atual. Apenas textos anteriormente selecionados são utilizados; o detector ainda pode selecionar texto incorreto. Pode melhorar a continuidade, mas não identifica falantes nem garante a gramática. Desative nas configurações se preferir tradução isolada.

### Aparência da legenda

| Campo | Descrição |
|---|---|
| Posição | Inferior (padrão) ou superior do canvas visível |
| Tamanho da fonte | 14–40 px |
| Largura | 40–95% da largura visível do jogo |
| Opacidade do fundo | 0–100%; texto permanece legível |
| Margem vertical | 0–80 px da borda escolhida |
| Texto / Fundo | Cores independentes |
| Borda da legenda | Liga/desliga contorno |
| Limite de exibição | Opcional: 3, 10, 15 ou 30 segundos. Pode ocultar uma fala ainda visível; sem limite por padrão. |
| Prévia | Mostra exemplo fictício; não traduz nem altera o jogo |

Use F11 quando desejar tela cheia; o fullscreen exclusivo do canvas pode ocultar o overlay HTML.

### Glossário e terminologia

`Editar glossário (JSON)` abre o arquivo do host. Pode digitar ou importar JSON. `Salvar no disco` valida e aplica sem reiniciar, preserva o anterior em `glossary.previous.json` e rejeita conflitos de versão. `Testar glossário` usa frases de teste no motor ativo (pode consumir a cota online). `Fechar` encerra o editor; alterações não salvas não são aplicadas.

```json
{
  "protected_terms": {"universe": ["Union", "Keyblade", "Firaga", "Fire"]},
  "contextual_magic": ["Fire"],
  "preferred_translations": {"Book of Prophecies": "Livro das Profecias"},
  "sentence_overrides": {"Stop it!": "Pare com isso!"}
}
```

`protected_terms`: grupos de termos que permanecem em inglês, incluindo nomes dos cinco Unions e magias. Correspondência por palavras inteiras e maiúsculas/minúsculas. `contextual_magic`: termos protegidos somente em contexto de magia, com regras heurísticas. `preferred_translations`: equivalências desejadas. `sentence_overrides`: frases completas revisadas; prevalecem sobre tradução automática. Termos duplicados e conflitos são recusados. Cada alteração cria uma versão distinta do cache. Em último caso, o motor traduz segmentos separados para evitar corromper termos; a gramática pode perder naturalidade.

### Captura e diagnóstico

| Campo | Descrição |
|---|---|
| Modo desenvolvedor | Mostra contadores e ferramentas de coleta |
| Busca completa | 1, 2 (padrão) ou 4 segundos após terminar a última busca completa; entre elas, o detector revalida endereços já encontrados a cada ~200 ms. Uma perda dos endereços pode antecipar a busca. |
| Reiniciar detector | Cancela a busca em andamento e descarta os endereços rastreados, sem recarregar o jogo, trocar provedor ou apagar dados. |
| Somente candidatos únicos | Modo estrito para a sessão atual. Desativa a escolha automática entre candidatos múltiplos; útil se o rastreamento experimental mostrar texto errado. |
| Mover painel | Alterna canto superior/inferior |
| Restaurar padrão | Restaura preferências de interface; não apaga o jogo |
| Correto / Sem fala / Incorreto | Marca observações no log da sessão |
| Não captou | Registra omissão; com texto exato no campo, executa diagnóstico adicional da memória |
| Fala real | Texto opcional para diagnóstico |
| Calibrar fala | Com a fala original completa visível, tenta confirmar uma correspondência única na memória e usá-la como âncora de captura. Não traduz correspondências parciais nem escolhe um endereço arbitrário. |
| Traçar transições | Registro opcional de metadados das buscas e cliques no canvas; até 800 entradas |
| Exportar JSON | Log privado da sessão, sem API Key; pode conter falas e spoilers |

OCR e contexto são experimentais. `/diagnostics` verifica recursos do navegador sem traduzir diálogos; não garante compatibilidade completa. O detector combina correspondências de strings em memória com rastreamento temporal e recuperação de endereços. Calibração exige correspondência única e inteira, sem expirar por tempo de leitura. Ainda é uma heurística: pode omitir falas ou mostrar texto residual. Se isso ocorrer, experimente modo estrito, timeout opcional ou OCR local. O log mantém até 1500 eventos e informa descartes; metadados de candidatos rejeitados não incluem seus textos brutos.

### Dados e preferências

`Exportar dados do addon` e `Importar dados` tratam preferências e cache do navegador; não incluem o save do jogo nem o banco central completo. Os dados centrais ficam na pasta da instalação:

| Arquivo | Conteúdo |
|---|---|
| `data/launcher.json` | Caminho local e autorização Google |
| `data/deepl.key` | Chave DeepL opcional, criada manualmente; texto simples |
| `data/settings.json` | Preferências e motor selecionado |
| `data/cache.sqlite3` | Cache de respostas online, limitado a 5000 entradas |
| `translations/glossary.json` | Glossário personalizado |
| `translations/glossary.previous.json` | Última revisão anterior |
| `translations/glossary.default.json` | Glossário inicial |
| `translations/reviewed.json` | Dicionário de frases revisadas |

Para backup do addon, encerre o backend e copie `data/` e `translations/glossary.json` para armazenamento privado; exclua `data/deepl.key` se não quiser copiar a credencial. Cache nativo também pode ficar no navegador. As preferências são salvas após breve debounce. O addon não escreve nem sincroniza saves do jogo. Não apague seu perfil antigo. O port original apresentou perda de personalização de Union χ. O UX Save Fix 1.0 independente, fornecido pelo usuário, corrigiu esse problema no port; esta beta aceita tanto o Worker original R03 quanto o Worker específico dessa correção. Não inclui nem instala o fix, não modifica o sistema de salvamento e bloqueia Workers desconhecidos. A combinação foi testada em Union χ no Linux e Windows durante a preparação desta versão. A introdução de Dark Road foi validada em gameplay no Linux; a campanha completa permanece sem validação.

### Atualizar uma instalação anterior

Encerre o backend, faça backup de `data/` e `translations/glossary.json`, e extraia o ZIP novo sobre a pasta ChiriLingo existente. Os pacotes não contêm esses dados personalizados. Mantenha o mesmo navegador, perfil e origem HTTP. O OCR começa desligado após a atualização.

## 3. Acesso e segurança

Padrão: exclusivamente loopback. Não exponha à internet. Acesso LAN é opcional para rede privada confiável e exige senha de sessão; HTTP Basic não cifra tráfego. Se precisar testar LAN, com o launcher parado, use `python3.13 serve.pyc --game CAMINHO --bind IP_PRIVADO --google` (use `python3.14` para o ZIP correspondente; no Windows, `_runtime\python.exe`). Informe senha exclusiva de pelo menos 12 caracteres ASCII e restrinja o firewall aos dispositivos autorizados. Acesse o endereço impresso; não requer Python no cliente. DeepL fica indisponível em LAN HTTP. Os recursos ainda podem precisar de seleção no cliente; carregamento remoto completo não está implementado.

A API limita origens, cabeçalhos Host, token CSRF, rotas, tamanhos e consumo de tradução; usa destinos externos fixos, SQLite parametrizado e não retorna credenciais. Ainda é uma beta sem auditoria independente, não um servidor para exposição pública. Use somente um port confiável: o JS do jogo e o addon compartilham a origem, e código malicioso, malware ou extensões podem observar a página. Em especial, não confie em HTML recebido de terceiros desconhecidos. O backend `http.server` não deve ser publicado na internet.

## 4. Compatibilidade e limitações

| Plataforma / navegador | Estado |
|---|---|
| Linux Chromium | Validado em versões anteriores e testes de interface simulados |
| Linux Zen (Gecko) | Validado em gameplay, incluindo OCR opcional |
| Windows x64 / Zen (Gecko) | Preparação automática do runtime e gameplay validadas em teste da PR02 |
| Windows Chromium / Firefox oficial | Validação específica pendente |
| Dark Road | Introdução validada em Linux / Zen com DeepL; campanha completa pendente |

O detector continua heurístico. Tradução contextual e OCR podem falhar; outros navegadores e suporte multilíngue ficam fora desta beta. Os pacotes de uso não incluem fontes Python/JS separados, jogo, credenciais ou dados do desenvolvedor. Bytecode e JavaScript entregue ao navegador podem ser analisados e extraídos; o empacotamento não é uma proteção absoluta.

## 5. Licença e créditos

O ChiriLingo é um software proprietário de uso gratuito, destinado a fins pessoais e não comerciais. Consulte a [licença](LICENSE.txt) e os [créditos](CREDITS.md). O código-fonte permanece privado. Compartilhe o link oficial de download em vez de redistribuir o pacote.
