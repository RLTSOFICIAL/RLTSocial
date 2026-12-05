# RLT Social — Orkut + RLTSTube

Projeto inicial de rede social em HTML, CSS e JavaScript, preparado para GitHub Pages e Supabase.

## O que já funciona
- Cadastro e login com e-mail e senha.
- Perfil com nome e descrição.
- Mural de publicações compartilhado entre usuários.
- RLTSTube: envio de vídeos e listagem para usuários autenticados.
- Regras básicas de acesso no banco e no armazenamento.

## 1. Criar o backend gratuito
1. Crie um projeto em https://supabase.com.
2. Abra **SQL Editor** e execute todo o conteúdo de `supabase.sql`.
3. Abra **Storage** e crie um bucket chamado `rltstube`.
4. Marque o bucket como **Public** para que os vídeos possam ser reproduzidos pelos links públicos.
5. Em **Project Settings > API**, copie o Project URL e a chave `anon`/`publishable`.

## 2. Configurar o site
Abra `index.html` e, no fim do arquivo, procure:
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`

Substitua os textos `COLE_AQUI...` pelos valores do seu projeto Supabase.
Use somente a chave pública anon/publishable. **Nunca coloque a chave `service_role` no HTML ou no GitHub.**

## 3. Publicar no GitHub Pages
1. Crie um repositório no GitHub, por exemplo `rlt-social`.
2. Envie `index.html` para a raiz do repositório.
3. Abra **Settings > Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde a publicação e abra o endereço informado pelo GitHub.

## Observações importantes
- GitHub Pages hospeda apenas o frontend. O Supabase cuida de autenticação, banco e arquivos.
- O limite de 100 MB por vídeo é uma proteção simples do frontend; ajuste conforme seu plano e sua infraestrutura.
- O envio atual usa upload padrão do Supabase Storage. Para vídeos grandes ou conexões instáveis, implemente upload resumable/TUS.
- Um bucket público permite que quem tiver o link do vídeo o reproduza. A leitura da lista de vídeos continua exigindo login no app.
- Antes de abrir a rede ao público, revise moderação, denúncias, limites de uso, privacidade, termos e políticas de conteúdo.
- Esta é uma primeira versão: amigos, comunidades, comentários, curtidas e notificações estão planejados, mas ainda não implementados.
