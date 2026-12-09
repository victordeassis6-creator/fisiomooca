# Site Centro de Fisioterapia da Mooca

Site estático (HTML, CSS e JavaScript puros). Não precisa de build.

## Como atualizar o site no ar

O repositório victordeassis6-creator/fisiomooca está ligado ao projeto "fisiomooca" na Vercel,
que publica a raiz do repositório a cada commit.

1. Descompacte o zip: ele gera uma pasta chamada `site-fisiomooca`.
2. No GitHub, abra o repositório e use Add file > Upload files.
3. Abra a pasta `site-fisiomooca`, selecione tudo o que está dentro dela e arraste para o GitHub
   (o conteúdo da pasta, não a pasta em si). Confirme em Commit changes.

Os arquivos novos substituem os antigos e a Vercel publica sozinha em cerca de um minuto.
O arquivo index.html precisa ficar na raiz do repositório.

## Antes de apontar o domínio

- As URLs canônicas e o sitemap usam https://fisiomooca.com.br.
- As imagens do banner de compartilhamento (WhatsApp) usam o endereço https://fisiomooca.vercel.app, que continua funcionando depois que o domínio for ligado.
- O arquivo vercel.json redireciona /terapias (site antigo) para a seção de tratamentos.
- Os três artigos do blog são rascunhos e precisam de revisão do fisioterapeuta responsável.
