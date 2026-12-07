# Gerenciador de Pix

Página única em HTML para gerar cobranças Pix com **QR Code** e **Pix Copia e Cola**, prontas para enviar ao cliente em PDF ou em uma página HTML.

Pensado para quem vende pela internet e precisa gerar cobranças rápidas, direto na própria chave Pix, sem intermediários.

## Acesso

https://rubenbruno89.github.io/pix_adm/

## Recursos

- Geração do código Pix (BR Code) no padrão do Banco Central, com cálculo do CRC16
- QR Code em alta resolução
- Botão para copiar o Pix Copia e Cola
- **PDF** (A5) com nome do recebedor, valor, QR Code e Copia e Cola
- **Página HTML** independente, com QR Code e botão de copiar, para enviar como arquivo
- Histórico das últimas 30 cobranças, com recarga em um toque
- Dados da chave, nome e cidade salvos no navegador
- Tema claro e escuro automático, com layout para celular

## Como usar

1. Escolha o **tipo da chave** (CPF/CNPJ, celular, e-mail ou chave aleatória) e digite a **chave Pix**.
2. Informe o **nome do recebedor** (até 25 caracteres) e a **cidade** (até 15 caracteres).
3. Para cada venda, preencha:
   - **Valor (R$)**: opcional. Se ficar vazio, o cliente digita o valor ao pagar.
   - **Nº do pedido**: opcional. Vai dentro do código Pix e ajuda a conciliar o pagamento.
   - **Cliente / produto**: opcional. Aparece só no PDF e na página, não no código.
4. Toque em **Gerar cobrança**.
5. Use um dos botões:
   - **Copiar Pix Copia e Cola**: copia o código para colar no WhatsApp ou onde preferir.
   - **Baixar PDF**: salva o PDF para enviar ao cliente.
   - **Baixar página HTML**: salva a página de pagamento.

No celular, salvar o PDF ou a página abre a folha de compartilhamento, e você envia direto pelo WhatsApp ou outro app.

## Formato da chave

| Tipo | Como digitar | O que o app faz |
|------|--------------|-----------------|
| CPF / CNPJ | Com ou sem pontuação | Remove tudo que não for número |
| Celular | Com DDD, com ou sem +55 | Converte para o formato `+55DDDNÚMERO` |
| E-mail | Como cadastrado | Usa o texto como está |
| Aleatória | Colar a chave completa | Usa o texto como está |

## Observações

- O Pix é do tipo **estático**: o mesmo código pode ser pago mais de uma vez e o banco não identifica quem pagou. Use o número do pedido e confira o extrato para conciliar.
- Nome e cidade são convertidos para maiúsculas, sem acentos nem símbolos, como exige o padrão do Banco Central.
- O histórico e as configurações ficam guardados apenas no navegador usado. Limpar os dados do navegador apaga tudo.
- Nenhum dado é enviado para servidores. O código, o QR Code e os arquivos são gerados no próprio dispositivo.
- Teste cada novo cadastro de chave com um valor pequeno antes de usar com clientes.

## Tecnologias

- HTML, CSS e JavaScript em um único arquivo
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, para o QR Code
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1, para o PDF
- 
