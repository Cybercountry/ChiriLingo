# Histórico de versões

## v0.2.8 — Beta de manutenção

- Recuperação limitada de falhas temporárias e de limites dos provedores; troca de motor sem recarregar.
- Recuperação restrita de novas falas após suspensão de âncoras curtas e reutilização de endereços, com confirmação por varreduras completas.
- OCR aguarda brevemente a estabilidade dos candidatos e descarta conjuntos sem possibilidade de confirmação única.
- Proteção de Strelitzia, Brain, Lauriam, Elrena, Ven, Ventus e Aladdin; preservação de Skuld e outros nomes já cadastrados. Atualização dos glossários padrão anteriores, sem sobrescrever os personalizados.
- Revisão contextual de diálogos e rejeição de traduções automáticas vazias ou compostas apenas de pontuação quando a origem contém texto, inclusive no cache.
- Retomada isolada de traduções contextuais inválidas.
- Correção automática de lamp → lâmpada quando o motor retorna abajur, inclusive no cache; revisão pontual de terminologia e concordância.

## v0.2.7 — Beta de manutenção

- Pausa de requisições independente para Google e DeepL; diagnóstico distingue limitação do provedor, contenção e limite da sessão.
- Revisão de traduções, incluindo Ephemer e Fera; atualização do glossário padrão sem sobrescrever glossários personalizados.
- OCR evita enviar quadros com candidatos já alterados e não reinicia a espera apenas por realocação de endereços.
- Eventos repetidos de truncamento agrupados; contadores mantidos no diagnóstico.

## v0.2.5 — Beta de desempenho e compatibilidade

- Varredura de memória otimizada, sem alterar as regras do seletor.
- OCR auxiliar com intervalo adaptativo quando os candidatos permanecem ambíguos e inalterados. Continua opcional e desativado por padrão.
- Descarte de contexto após ausência prolongada de fala e revisão de traduções, incluindo nomes dos anões.
- Desconexões HTTP esperadas deixam de ser registradas como falhas internas.
- Linux: alvos de bytecode separados para CPython 3.13 e 3.14. Backend em Python 3.14 validado em gameplay; Windows mantém o runtime portátil 3.13.
- Introdução de Dark Road validada no Linux com Zen e DeepL; campanha completa ainda não testada.

## v0.2.0 — Beta de amadurecimento técnico

- Simplificação da renderização das legendas e limite opcional de exibição (desativado por padrão).
- Limite de entradas no cache em memória e uma nova tentativa em caso de contenção temporária no servidor local.
- Diagnóstico aprimorado de erros HTTP, sem registrar credenciais ou conteúdo dos diálogos.
- Revisão de traduções de diálogos.
- Windows x64: runtime Python 3.13 isolado, preparado automaticamente no primeiro início; validado com Zen na PR02, sem instalação global do Python.
- Arquivo local opcional para a chave DeepL; a configuração temporária pela interface continua sendo o padrão.
- Licença, créditos e documentação atualizados. Scanner, configuração padrão do OCR e formatos de armazenamento preservados.
- Linux requer CPython 3.13. A validação completa de Dark Road e o suporte a Python 3.14 no Linux continuam pendentes.

## v0.1.5 — Beta de confiabilidade (2026-12-16)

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
