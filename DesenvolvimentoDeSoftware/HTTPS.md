# 🧑‍💻 HTTPS
## Porque o HTTPS existe?
<p align="justify">
O HTTP (Hypertext Transfer Protocol) transfere dados em texto puro. Isso significa que qualquer intermediário (provedores, roteadores e outros), podem ler e alterar o documento. O HTTPS resolve adicionando uma camada de segurança criptografando por meio do protocolo TLS (Transport Layer Security). O HTTPS garante três pilares essenciais:
<ul>
<li>Confidencialidade: ninguém no meio consegue ler o conteúdo da mensagem.</li>
<li>Integridade: ninguém consegue alterar os dados em trânsito sem que isso seja detectado.</li>
<li>Autenticidade: o navegador confirma que esta falando com o servidor legítimo do domínio acessado.</li>

## Como o TLS funciona 
A criptografia na web combina dois tipos de criptografia cada um com uma tarefa:
<ul>
<li>Criptografia assimétrica: usa um par de chaves ligadas matematicamente. O que é criptografado com a chave pública só pode ser descriptografado com a chave privada. É mais pesada computacionalmente mas resolve o problema de trocar segredos com segurança no inicio da conexão.</li>
<li>Criptografia simétrica: usa a mesma chave para criptografar e descriptografar. É muito mais rápida para enviar grandes volumes de dados durante a navegação.

### O TLS Handshake
Antes da página ou dados da aplicação começarem a trafegar de fato, cliente (navegador) e servidor fazem uma negociação chamada de handshake.
</p>
