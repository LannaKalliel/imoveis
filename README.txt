GL Consórcios — Site (versão estática)
======================================

Arquivos incluídos:
- index.html       -> Página principal (HTML + CSS + JS)
- vercel.json      -> Config para deploy na Vercel (opcional)
- README.txt       -> Este arquivo com instruções

Como usar localmente:
1. Crie uma pasta no seu computador e salve os três arquivos nela.
2. Abra o arquivo index.html em um navegador moderno (Chrome, Edge, Firefox).
3. O site é totalmente estático — não precisa de servidor, mas para funcionalidades reais (envio de formulários, integração com CRM) será necessário backend.

Imagens:
- As imagens do layout usam links públicos (Unsplash). Se deseja usar imagens próprias:
  - Substitua as URLs das tags <img src="..."> em index.html pelos caminhos das suas imagens (ex.: /assets/casa.jpg).
  - Crie uma pasta "assets" e coloque suas imagens lá.

Personalizações recomendadas:
- Trocar telefones, e-mail e endereço no bloco "Fale conosco".
- Ajustar textos, taxas e regras do simulador conforme o edital do consórcio da administradora.
- Substituir o robo-chat por um serviço real (ex.: Zendesk, Intercom, Botpress) para log e atendimento humano.

Deploy rápido (Vercel):
1. Crie conta em vercel.com (se ainda não tiver).
2. Faça um repositório no GitHub com estes arquivos.
3. Importe o repositório no Vercel — o deploy será automático.
4. O arquivo vercel.json presente neste pacote fornece uma configuração básica.

Notas técnicas:
- O simulador implementado é uma estimativa simples para fins demonstrativos. Consórcios não funcionam com juros compostos da mesma forma que empréstimos; é imprescindível consultar o contrato/grupo e a administradora.
- Chat: o "Robo-GL" é um bot local simples (JS). Para suporte real, integre com uma plataforma de chat ou back-end que receba/registre mensagens.

Se quiser, eu:
- adapto o design para incluir a sua logo e imagens específicas,
- transformo em projeto com separação de arquivos (CSS/JS externos),
- e gero um zip pronto para download.

Criado para: GL Consórcios
Data: (arquivo gerado automaticamente)
