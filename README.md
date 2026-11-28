# MMS Protege — One Page

Site institucional responsivo da MMS Protege — Redes de Proteção.

## Páginas e funcionalidades
- Landing page única com navegação por seções: Início, Serviços, Benefícios, Galeria, Redes Sociais e Contato.
- Menu normal no topo do desktop e **apenas o botão de três linhas fixo após rolar a tela**; no celular, o botão compacto fica visível desde o início.
- Botão flutuante do WhatsApp com ícone vetorial, apontando para **+55 13 99723-0306**.
- Formulário para nome, tipo de serviço e observações; abre o WhatsApp com uma mensagem pronta, que o visitante precisa confirmar.
- Link para Instagram: https://www.instagram.com/mmsprotege/.
- Layout sem framework, adaptado para navegadores móveis e navegador interno do Instagram.
- Metadados básicos de SEO. Título e descrição configurados.

## Abrir
Abra `index.html` localmente ou publique o repositório em Cloudflare Pages, Vercel, Netlify ou GitHub Pages (diretório raiz, sem comando de build).

## Imagens
A pasta `assets/` inclui **ilustrações SVG provisórias** para que o site funcione imediatamente sem imagens quebradas.

**Para usar os arquivos oficiais da empresa**, substitua as referências no `index.html`:
- `assets/logo-mms.svg` → logo circular oficial com fundo transparente (recomendado PNG/WebP).
- `assets/janelas.svg` → foto real de rede em janela.
- `assets/sacada.svg` → foto real de rede em sacada.
- `assets/escadas.svg` → foto real de rede em escada.
- `assets/playground.svg` → foto real de rede em playground.

Os SVGs são placeholders e **não** são as fotos reais nem o logo oficial enviado na conversa. Não publicar o site final para o cliente sem atualizar essas imagens.

## Personalização
Edite o texto, os serviços e as informações de contato diretamente em `index.html`. Os números de WhatsApp são `5513997230306` e o Instagram é `mmsprotege`.

## Próximos passos de produção
1. Inserir o logo oficial e as fotos reais autorizadas da MMS Protege.
2. Confirmar cidade/região atendida e eventual endereço para SEO local.
3. Configurar domínio, hospedagem, canonical, sitemap, robots e imagem Open Graph.
4. Testar a versão publicada em aparelhos reais, incluindo navegador interno do Instagram.
