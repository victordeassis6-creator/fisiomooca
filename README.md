# Site Centro de Fisioterapia da Mooca

Site estático (HTML, CSS e JavaScript puros). Não precisa de build.

## Como atualizar o site no ar

O repositório victordeassis6-creator/CENTRODEFISIO está ligado ao projeto "centrodefisio" na Vercel,
que publica a pasta `site-fisiomooca` a cada commit.

1. Descompacte o zip: ele gera uma pasta chamada `site-fisiomooca`.
2. No GitHub, abra o repositório e use Add file > Upload files.
3. Arraste a pasta `site-fisiomooca` inteira e confirme em Commit changes.

Os arquivos novos substituem os antigos e a Vercel publica sozinha em cerca de um minuto.
Não renomeie a pasta: a configuração da Vercel aponta para esse nome.

## Antes de apontar o domínio

- As URLs canônicas, o sitemap e os banners de compartilhamento usam https://fisiomooca.com.br.
- O arquivo vercel.json redireciona /terapias (site antigo) para a seção de tratamentos.
- Os três artigos do blog são rascunhos e precisam de revisão do fisioterapeuta responsável.
