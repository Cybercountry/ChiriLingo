# ChiriLingo — v0.1.0 beta

**Tradutor de diálogos em tempo real, não oficial, para um port web compatível de Kingdom Hearts Union χ / Dark Road.** Inspirado no Echoglossian. O addon detecta texto na memória WebAssembly do port e exibe uma legenda separada; não substitui a legenda original. Não inclui o jogo, seus recursos, nem instruções para obtê-lo ou instalá-lo. O usuário fornece um port compatível já existente. Sem associação com Square Enix ou Disney.

## 1. Requisitos e inicialização

- Linux ou Windows com **CPython 3.13 atualizado** (a edição empacotada é bytecode dessa versão, não executável autossuficiente). Sem bibliotecas Python adicionais. Navegador compatível com o port; Chromium e Zen são as referências testadas nas revisões anteriores.
- Extraia o ZIP da sua plataforma em uma pasta que possa manter. Linux: abra um terminal nessa pasta e execute `sh start-linux.sh`. Windows: dê dois cliques em `start-windows.cmd` (o launcher `py -3.13` ou `python` deve estar disponível).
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
- **DeepL:** selecione-o para revelar `DeepL API Key`, `Validar e ativar DeepL` e `Remover chave`. Use sua própria chave Free/Pro. A chave fica em memória do backend, não é persistida e precisa ser informada de novo após encerrar o processo. A edição/uso do DeepL está bloqueada no modo LAN HTTP. Não coloque a chave em logs, glossário, backups ou Git. Diálogos são enviados ao DeepL quando ele é utilizado.
- Ordem: substituições manuais de frase, traduções revisadas compatíveis com o glossário, cache e motor selecionado. Não há fallback silencioso para outro provedor online. Idioma fixo nesta beta: inglês → português; DeepL usa PT-BR; Google e Chromium usam `pt` genérico.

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
| Busca completa | 1, 2 (padrão) ou 4 segundos; menor intervalo pode aumentar custo de CPU |
| Mover painel | Alterna canto superior/inferior |
| Restaurar padrão | Restaura preferências de interface; não apaga o jogo |
| Correto / Sem fala / Incorreto | Marca observações no log da sessão |
| Não captou | Registra omissão; com texto exato no campo, executa diagnóstico adicional da memória |
| Fala real | Texto opcional para diagnóstico |
| Exportar JSON | Log privado da sessão, sem API Key; pode conter falas e spoilers |

`/diagnostics` verifica recursos do navegador sem traduzir diálogos. Não garante compatibilidade completa. A captura omite casos ambíguos; pode perder falas curtas ou exibir textos da interface. O scanner incremental é o mesmo da R16.1.

### Dados e preferências

`Exportar dados do addon` e `Importar dados` tratam preferências e cache do navegador; não incluem o save do jogo nem o banco central completo. Os dados centrais ficam na pasta da instalação:

| Arquivo | Conteúdo |
|---|---|
| `data/launcher.json` | Caminho local e autorização Google |
| `data/settings.json` | Preferências e motor selecionado |
| `data/cache.sqlite3` | Cache de respostas online, limitado a 5000 entradas |
| `translations/glossary.json` | Glossário personalizado |
| `translations/glossary.previous.json` | Última revisão anterior |
| `translations/glossary.default.json` | Glossário inicial |
| `translations/reviewed.json` | Dicionário de frases revisadas |

Para backup completo do addon, encerre o backend e copie `data/` e `translations/glossary.json` para armazenamento privado. Cache nativo também pode ficar no navegador. As preferências são salvas após breve debounce. O addon não escreve nem sincroniza saves do jogo. Não apague seu perfil antigo. A persistência do personagem no port de Union χ falhou inclusive sem addon; Dark Road precisa de teste separado.

## 3. Acesso e segurança

Padrão: exclusivamente loopback. Não exponha à internet. Acesso LAN é opcional para rede privada confiável e exige senha de sessão; HTTP Basic não cifra tráfego. Se precisar testar LAN, com o launcher parado, use `python3.13 serve.pyc --game CAMINHO --bind IP_PRIVADO --google` (no Windows, `py -3.13`). Informe senha exclusiva de pelo menos 12 caracteres ASCII e restrinja o firewall aos dispositivos autorizados. Acesse o endereço impresso; não requer Python no cliente. DeepL fica indisponível em LAN HTTP. Os recursos ainda podem precisar de seleção no cliente; carregamento remoto completo não está implementado.

A API limita origens, cabeçalhos Host, token CSRF, rotas, tamanhos e consumo de tradução; usa destinos externos fixos, SQLite parametrizado e não retorna credenciais. Mesmo assim, é uma beta privada sem auditoria independente, não um servidor de produção. Use somente um port confiável: o JS do jogo e o addon compartilham a origem, e código malicioso, malware ou extensões podem observar a página. Em especial, não confie em HTML recebido de terceiros desconhecidos. O backend `http.server` não deve ser publicado na internet.

## 4. Compatibilidade e limitações

| Plataforma / navegador | Estado |
|---|---|
| Linux Chromium | Base validada em revisões anteriores |
| Linux Zen | Google e DeepL validados na R15/R16.1 |
| Windows | Pacote preparado; execução real pendente |
| Ladybird | Seleção de pasta do port bloqueou o teste |
| GNOME Web | WebGL no Worker falhou no diagnóstico |
| Dark Road | Captura/progresso ainda não validados |

Suporte multilíngue, otimização Gecko e executáveis independentes são trabalhos posteriores. Esta versão não contém jogo, credenciais ou arquivos do desenvolvedor. O pacote de uso não traz fontes Python/JS separados, mas bytecode e JavaScript entregue ao navegador podem ser analisados e extraídos. Não confundir empacotamento fechado com proteção absoluta do código.
