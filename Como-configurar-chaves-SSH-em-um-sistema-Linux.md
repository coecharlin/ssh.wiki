Esta página explica uma chave pública e mostra como configurar chaves SSH em um servidor Linux ou do tipo Unix. Estou assumindo que você está usando servidor e cliente Linux ou Unix com o seguinte software:
Servidor OpenSSH SSHD
Cliente ssh OpenSSH e amigos no Linux (Ubuntu, Debian, {Free,Open,Net}BSD, RHEL, CentOS, MacOS/OSX, AIX, HP-UX e co).
O que é uma autenticação de chave pública?
O servidor OpenSSH suporta vários esquemas de autenticação. Os dois mais populares são os seguintes:

Autenticação baseada em senhas
Autenticação baseada em chave pública. É um método de segurança alternativo ao uso de senhas. Este método é recomendado em um servidor VPS, nuvem, dedicado ou mesmo baseado em casa.
Como configurar chaves SSH
Etapas para configurar chaves ssh seguras:

Crie o par de chaves ssh usando o ssh-keygencomando.
Copie e instale a chave ssh pública usando o ssh-copy-idcomando em um servidor Linux ou Unix.
Adicione-se à conta de administrador do grupo sudo ou wheel.
Desabilite o login de senha para a conta root.
Teste sua senha menos o login de chaves ssh usando ssh user@server-nameo comando.
Vamos ver todas as etapas em detalhes.