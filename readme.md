1. No GitHub, vá em :

 “Profile”  > “Settings”
“SSH and GPG Keys” > “New SSH key” 

2. No Power Shell, execute o comando: 
    1. Código: 
        
        ```powershell
        ssh-keygen -t rsa -b 4096 -C "email_da_conta_criada_no_git"
        ```
        
    2. Aperte “Enter” para confirmar todas as etapas até concluir; 
    3. Rode o comando 2:
        
        ```powershell
        cat .ssh/id_rsa.pub
        ```
        
    4. Irá abrir um código, selecione e copie o código.
2. Adicione a chave copiada e coloque um nome para a chave;

Vídeo de referência: https://www.youtube.com/watch?v=oNSIShMKP1s
