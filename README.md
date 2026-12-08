# Controle das Máquinas

Sistema simples para uma pequena rede de máquinas de bolinhas e vending: coletas (sangrias) com recibo,
compras, cotações com frete rateado, estoque e lucro do mês.

- **Página:** HTML estático, publicado no GitHub Pages.
- **Dados e login:** Firebase (Firestore + login com usuário e senha), plano grátis.
- **Perfis:** `admin` vê e altera tudo; `coletor` só lança coletas e vê as que ele mesmo lançou.

## Configuração (uma vez só)

### 1. Firebase
1. Acesse https://console.firebase.google.com e clique em **Criar projeto** (pode desativar o Google Analytics).
2. **Authentication → Começar → E-mail/senha → Ativar** (só a primeira chave) e salve.
3. **Authentication → Usuários → Adicionar usuário:** e-mail `seunome@kidiversao.app` e uma senha.
   Esse é o administrador principal. No sistema você entra só com `seunome` e a senha.
4. **Firestore Database → Criar banco de dados →** modo de produção, local `southamerica-east1 (São Paulo)`.
5. **Firestore → Regras:** cole o conteúdo de `firestore.rules`, troque `EMAIL_DO_ADMIN` por `seunome@kidiversao.app`
   (em minúsculas) e clique em **Publicar**.
6. **Configurações do projeto (engrenagem) → Seus apps → Web (`</>`)**, registre o app (não precisa de Hosting)
   e copie o objeto `firebaseConfig` para o arquivo `firebase-config.js`.

### 2. GitHub Pages
**Settings → Pages → Source: Deploy from a branch → Branch `main` / `(root)` → Save.**
Em um ou dois minutos o sistema fica em `https://vismidiaa.github.io/controle-kidiversao/`.

### 3. Primeiro acesso
1. Entre com o usuário que você criou (só `seunome`, sem o `@kidiversao.app`): ele vira administrador automaticamente.
2. Em **Ajustes → Acessos**, crie o usuário do coletor com uma senha inicial e o perfil **Coletor**.
   Cada pessoa pode trocar a própria senha depois, no botão **Trocar senha**.
   Se alguém esquecer a senha, remova o acesso e crie um usuário novo.

Os usuários viram endereços `usuario@kidiversao.app` só por dentro (o Firebase exige formato de e-mail).
Nenhum e-mail é enviado para esse endereço.
3. Para trazer os dados da versão antiga: na versão antiga, **Ajustes → Copiar backup (JSON)**;
   na nova, **Ajustes → Backup → Importar backup**, cole e confirme.

## Instalar no celular
Abra o link no Chrome (Android) ou no Safari (iPhone) e use **Adicionar à tela inicial**.
O app abre mesmo sem internet; o que for lançado offline é enviado quando a conexão voltar.

## Segurança
O código deste repositório é público, mas os dados não: o `firebase-config.js` só identifica o projeto.
Quem pode ler e gravar é definido pelas regras do Firestore, que só liberam os usuários cadastrados em **Acessos**.
