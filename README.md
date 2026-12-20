# ChiriLingo

ChiriLingo é um addon não oficial de tradução de diálogos em tempo real para ports web compatíveis de Kingdom Hearts Union χ e Dark Road. Exibe legendas em português sem substituir o texto original do jogo.

![Diálogo em inglês com legenda em português no ChiriLingo](docs/gameplay.webp)

*Captura real de Union χ em uma versão anterior do addon.*

## Download

Baixe a versão mais recente na página de [releases](https://github.com/Cybercountry/ChiriLingo/releases). O ChiriLingo está em beta.

| Pacote | Sistema |
| --- | --- |
| `linux.zip` | Linux com Python 3.13 |
| `linux-py314.zip` | Linux com Python 3.14 |
| `windows.zip` | Windows x64 |

O número da versão faz parte do nome dos arquivos. Use `SHA256SUMS.txt` para conferir a integridade dos downloads.

## Requisitos

- Um port web compatível já existente, com `index.html` e a pasta `Content`. O jogo e seus recursos não são distribuídos com o addon.
- Linux: CPython 3.13 ou 3.14, conforme o pacote escolhido. Windows 10/11 x64: Python preparado automaticamente na primeira execução.
- Navegador compatível com o port. Firefox/Gecko e Chromium são navegadores testados.
- Internet para Google, DeepL e downloads iniciais, quando necessários.

## Como usar

Extraia o ZIP em uma pasta com permissão de escrita.

**Linux:** abra um terminal na pasta extraída e execute:

```sh
sh start-linux.sh
```

**Windows:** dê dois cliques em `start-windows.cmd`. Na primeira execução, o ChiriLingo usa o Python Embedded oficial incluído, se disponível, ou baixa e verifica o runtime automaticamente. Não é necessário instalar Python no sistema.

Na primeira abertura, informe o caminho do port e escolha se deseja autorizar o Google online. O navegador padrão abrirá em `http://127.0.0.1:8765/`. Carregue os recursos do jogo como de costume, selecione o provedor de tradução e jogue normalmente.

A captura inicia automaticamente. Mantenha o terminal aberto durante o uso; encerre com `Ctrl+C`. Para alternar a visibilidade da legenda sem pausar a captura, use `Alt+L`. Prefira `F11` para tela cheia, pois o modo exclusivo do canvas pode ocultar a legenda.

Para selecionar outra pasta do jogo, execute o launcher com `--change-game`. Use `--help` para consultar as demais opções, incluindo `--local-only`, `--no-ocr`, `--configure-google` e `--no-open`.

## Provedores de tradução

| Motor | Funcionamento |
| --- | --- |
| Chromium local | Offline após a preparação do modelo, sem chave. Disponível somente em navegadores compatíveis; pode exigir o botão **Ativar tradutor**. |
| Google online (experimental) | Sem chave, mediante autorização. Integração não oficial sujeita a mudanças e limites do serviço. |
| DeepL | Requer chave pessoal da API Free ou Pro. Selecione DeepL, informe a chave e clique em **Validar e ativar DeepL**. |

O idioma é inglês para português. DeepL usa PT-BR; Google e Chromium usam português genérico. O addon não troca de provedor online silenciosamente.

### Chave DeepL persistente (opcional)

A chave inserida pela interface vale apenas para a sessão. Para reutilizá-la entre sessões, feche o ChiriLingo e crie `data/deepl.key` na pasta da instalação, com a chave em uma única linha, sem aspas. No Windows, verifique se o nome não termina em `.txt`. No Linux, execute `chmod 600 data/deepl.key`.

A variável de ambiente `KHUX_DEEPL_KEY`, se definida, tem prioridade sobre o arquivo. Na próxima abertura, selecione DeepL. A chave no arquivo fica em texto simples; não compartilhe esse arquivo. Para desativar a persistência, apague-o e remova a variável de ambiente, se utilizada. O botão de remoção da chave afeta apenas a sessão.

## Configuração

A aparência das legendas pode ser ajustada no painel: posição, fonte, largura, fundo e margem. As preferências são salvas automaticamente. O limite de exibição é opcional (3, 10, 15 ou 30 segundos); por padrão, não há limite. Quando ativado, ele também pode ocultar uma fala que ainda esteja visível.

### Glossário

Use **Editar glossário (JSON)** para preservar termos do universo de Kingdom Hearts, definir traduções preferidas ou revisar frases completas. É possível importar JSON e salvar as alterações sem reiniciar.

```json
{
  "protected_terms": {"universe": ["Union", "Keyblade", "Firaga", "Fire"]},
  "contextual_magic": ["Fire"],
  "preferred_translations": {"Book of Prophecies": "Livro das Profecias"},
  "sentence_overrides": {"Stop it!": "Pare com isso!"}
}
```

`protected_terms` mantém termos no original; `contextual_magic` limita essa proteção ao contexto de magia; `preferred_translations` define equivalências e `sentence_overrides` substitui frases completas. As revisões manuais têm prioridade sobre a tradução automática. A função **Testar glossário** usa o motor selecionado e pode consumir sua cota online.

### OCR auxiliar (experimental)

Desativado por padrão a cada carregamento. Pode ajudar quando o detector perde falas ou seleciona texto incorreto. Instale Tesseract com o idioma inglês (`eng`) e habilite a opção em **Configurações → Captura e diagnóstico**.

### Tradução contextual (experimental)

Ativa por padrão. Utiliza falas anteriores selecionadas para melhorar a continuidade da tradução. Pode ser desativada nas configurações.

## Compatibilidade e limitações

O addon aceita Workers reconhecidos do port, incluindo a variante UX Save Fix 1.0, fornecida separadamente. A geração é interrompida caso o Worker seja desconhecido.

A captura pode ocasionalmente perder uma fala ou exibir texto residual. Se ocorrer, use **Reiniciar detector**; se persistir, habilite o modo desenvolvedor e experimente **Calibrar fala** com o texto original completo, o modo de candidatos únicos ou o OCR auxiliar. A página `/diagnostics` ajuda a verificar recursos do navegador. O JSON de diagnóstico pode conter diálogos e spoilers: compartilhe-o apenas quando necessário.

## Atualização e backup

Feche o ChiriLingo antes de atualizar. Faça uma cópia de segurança da pasta `data/` e de `translations/glossary.json`; depois extraia o novo ZIP sobre a instalação existente. Guarde a cópia em local privado, principalmente se contiver `deepl.key`.

A exportação de dados pela interface inclui preferências e cache do navegador, mas não substitui o backup dos arquivos locais. Os saves pertencem ao port: o ChiriLingo não os altera nem os inclui nos backups. Para preservar o progresso, mantenha o mesmo perfil do navegador e endereço HTTP.

Glossários padrão de versões anteriores são atualizados automaticamente. Se você personalizou o seu, ele será preservado; use o editor para incluir novos termos. A atualização do glossário utiliza um cache separado.

## Privacidade e segurança

- O addon funciona localmente por padrão, em `127.0.0.1`. Não o exponha à internet; utilize apenas um port e extensões de navegador confiáveis.
- Google e DeepL recebem os diálogos necessários à tradução quando selecionados; o OCR processa imagens localmente, sem enviá-las aos provedores.
- O acesso LAN é opcional, exige senha de sessão e utiliza HTTP sem criptografia. Use somente em rede privada confiável. DeepL e OCR ficam indisponíveis nesse modo.
- O ChiriLingo é uma beta sem auditoria de segurança independente.

Para testar acesso LAN, feche o addon e execute `python3.13 serve.pyc --game CAMINHO --bind IP_PRIVADO --google` (use `python3.14` para o pacote correspondente ou `_runtime\python.exe` no Windows). Informe uma senha exclusiva com pelo menos 12 caracteres ASCII e restrinja o firewall aos clientes autorizados. O carregamento remoto de recursos pode exigir seleção no navegador cliente.

## Licença e créditos

Software proprietário gratuito para uso pessoal e não comercial. O código-fonte permanece privado. Consulte a [licença](LICENSE.txt), os [créditos](CREDITS.md) e o [histórico de versões](CHANGELOG.md).
