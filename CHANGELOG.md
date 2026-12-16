# Changelog

## v0.1.5 — Reliability beta (2026-12-16)

- Rastreamento temporal, recuperação de endereços entre cenas e mundos, calibração manual sem expiração por tempo de leitura.
- Correções de falas curtas e fragmentos sem pontuação, filtragem do placeholder residual `test` e validação adicional de objetos de fundo.
- Otimizações de varredura para Gecko, buscas rápidas, cancelamento e reinício do detector sem fechar o jogo.
- OCR auxiliar local experimental, desligado por padrão a cada carregamento; Tesseract com `eng` opcional, processamento local e confirmação de candidatos de memória.
- Tradução contextual experimental, cache contextual versionado, ajustes de pontuação e dicionário revisado ampliado.
- Proteção contra respostas atrasadas de provedores e OCR, logs limitados e trace opcional de transições.
- Compatibilidade com o Worker original R03 e com o Worker auditado do UX Save Fix 1.0 externo; versões desconhecidas continuam bloqueadas. Nenhum patch de save ou jogo é distribuído.
- Pacotes Linux e Windows com CPython 3.13; idioma inglês → português mantido.
- DEV 01/02 testadas no Zen; DEV 03 e build final com validação automatizada, sem nova rodada completa de gameplay. Windows nativo e Dark Road permanecem pendentes.

## v0.1.0 — beta (2026-12-15)

- Primeira beta privada, baseada na R16.1 validada no Zen.
- Captura inicia automaticamente após a preparação do host; provedores autorizados são ativados automaticamente.
- Interface ChiriLingo: grupos de configurações recolhíveis, estado simples, legenda inferior por padrão, controles de aparência e diagnóstico separados.
- Launchers Linux/Windows com caminho e autorização Google lembrados; abertura do navegador padrão.
- Glossário editável e cache persistente preservados, credenciais DeepL somente em memória.
- Scanner preservado byte por byte; idioma continua inglês → português.
- Pacotes separados por plataforma, sem assets originais; fonte privado separado.
- Pendente: validação da beta no jogo real, Windows, Dark Road, compatibilidade experimental com WebKit/LibWeb, tradução multilíngue e executáveis standalone.
