# Residência - Mato Grosso do Sul

Portal de pesquisa sobre atividades coletivas de saúde sexual e reprodutiva na Atenção Primária à Saúde de Mato Grosso do Sul, no período de 2016 a 2025.

## Publicação

O GitHub Pages deve publicar a pasta `/docs` da branch `main`.
O portal abre pelo endereço do Pages, e não pela visualização do arquivo HTML no GitHub.

## Conteúdo protegido

A página de acesso é pública. O resumo dos achados, o banco, o dicionário e os PDFs estão em um único conteúdo criptografado em `docs/vault.json`.
Nenhum PDF ou banco em texto aberto deve ser incluído neste repositório.

O navegador deriva uma chave com PBKDF2-SHA-256 (600.000 iterações) e abre o conteúdo com AES-256-GCM. A senha não está no código nem no repositório. Não é utilizado login individual do GitHub. Como os arquivos criptografados são públicos, a resistência a tentativas de adivinhação depende da força da senha compartilhada.

A senha não fica em armazenamento persistente do navegador. Recarregar a página ou usar **Sair** encerra a visualização. Downloads feitos pelo usuário permanecem no dispositivo dele.

## Atualização

O script `tools/encrypt.mjs` recebe o JSON privado por `--input` e a senha pela entrada padrão oculta. O JSON privado deve permanecer fora deste repositório. Atualize somente os arquivos criptografados resultantes.

O PDF metodológico revisado é uma proposta de redação para revisão da autora e da orientação. O documento original assinado não integra o portal.

Fonte dos dados: Ministério da Saúde, SIAPS, API pública de Práticas Assistenciais. Não há coleta de dados individuais dos participantes.
