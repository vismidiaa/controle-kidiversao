# Controle das Máquinas

Sistema simples para uma pequena rede de máquinas de bolinhas e vending: coletas (sangrias) com recibo,
compras, cotações com frete rateado, estoque e lucro do mês.

- **Página:** HTML estático, publicado no GitHub Pages.
- **Dados e login:** Firebase (Firestore + login com Google), plano grátis.
- **Perfis:** `admin` vê e altera tudo; `coletor` só lança coletas e vê as que ele mesmo lançou.

## Configuração (uma vez só)

### 1. Firebase
1. Acesse https://console.firebase.google.com e clique em **Criar projeto** (pode desativar o Google Analytics).
2. **Authentication → Começar → Login com Google → Ativar** e salve.
3. **Authentication → Configurações → Domínios autorizados → Adicionar domínio:** `vismidiaa.github.io`.
4. **Firestore Database → Criar banco de dados →** modo de produção, local `southamerica-east1 (São Paulo)`.
5. **Firestore → Regras:** cole o conteúdo de `firestore.rules`, troque `EMAIL_DO_ADMIN` pelo seu e-mail
   Google (em minúsculas) e clique em **Publicar**.
6. **Configurações do projeto (engrenagem) → Seus apps → Web (`</>`)**, registre o app (não precisa de Hosting)
   e copie o objeto `firebaseConfig` para o arquivo `firebase-config.js`.

### 2. GitHub Pages
**Settings → Pages → Source: Deploy from a branch → Branch `main` / `(root)` → Save.**
Em um ou dois minutos o sistema fica em `https://vismidiaa.github.io/controle-kidiversao/`.

### 3. Primeiro acesso
1. Entre com o e-mail que você colocou nas regras: ele vira administrador automaticamente.
2. Em **Ajustes → Acessos**, adicione o e-mail Google do coletor com o perfil **Coletor**.
3. Para trazer os dados da versão antiga: na versão antiga, **Ajustes → Copiar backup (JSON)**;
   na nova, **Ajustes → Backup → Importar backup**, cole e confirme.

## Instalar no celular
Abra o link no Chrome (Android) ou no Safari (iPhone) e use **Adicionar à tela inicial**.
O app abre mesmo sem internet; o que for lançado offline é enviado quando a conexão voltar.

## Segurança
O código deste repositório é público, mas os dados não: o `firebase-config.js` só identifica o projeto.
Quem pode ler e gravar é definido pelas regras do Firestore, que só liberam os e-mails cadastrados em **Acessos**.
