# Desafio Técnico – Desenvolvedor Laravel
**Objetivo**: Criar uma biblioteca que facilite a integração de múltiplos gateways de pagamento (como Stripe, PayPal, e soluções locais como e-Mola e Multicaixa) usando o Laravel.

**Descrição**: Você será desafiado a desenvolver uma biblioteca Laravel (ou pacote) que permita a integração de diversos gateways de pagamento, fornecendo uma interface única para diferentes provedores de pagamento, de modo que os clientes possam escolher o método que melhor se adapte às suas necessidades.

## Instruções:
### Escolha dos Gateways de Pagamento:
* Implemente pelo menos dois dos seguintes gateways internacionais: Stripe e PayPal.
* Implemente pelo menos um gateway de pagamento local: e-Mola ou Multicaixa.
### Estrutura da Biblioteca:
* A biblioteca deve ser um pacote instalável via Composer.
* Ela deve ter uma interface comum para processar pagamentos, independente do gateway escolhido.
* Deve suportar operações básicas como: criação de pagamento, verificação de status, e reembolsos.
### Flexibilidade e Configuração:
* A configuração de cada gateway de pagamento deve ser feita de forma simples via arquivos de configuração no Laravel (config/payment.php).
* O pacote deve permitir a alternância entre gateways de pagamento com base nas configurações do cliente, possibilitando o uso de múltiplos gateways na mesma aplicação.
### Implementação Técnica:
* Use o Laravel Cashier para os gateways internacionais como Stripe e PayPal.
* Para os gateways locais, implemente uma solução customizada que se conecte às APIs de e-Mola e Multicaixa (escolha qualquer outra opcao nacional proxypay, unitelmoney etc).
* Use Laravel Queues para garantir que o processamento de pagamentos assíncronos funcione adequadamente.
### Documentação:
* Inclua uma documentação clara no arquivo README.md explicando como instalar e configurar o pacote, além de exemplos de uso para cada gateway de pagamento.
* Detalhe como adicionar novos gateways à biblioteca.
### Teste Automatizado:
* Implemente testes unitários para garantir que a biblioteca funciona corretamente em cenários comuns e extremos, usando o PHPUnit.
Entregáveis:
* Um repositório GitHub contendo o código da biblioteca.
* Um arquivo README.md com instruções detalhadas de instalação e uso.
* Um conjunto de testes automatizados cobrindo os principais fluxos de pagamento.
### Critérios de Avaliação:
* Funcionalidade: A biblioteca atende aos requisitos e permite processar pagamentos usando múltiplos gateways.
* Qualidade do Código: O código é limpo, organizado, e segue as boas práticas de desenvolvimento Laravel.
* Documentação: A documentação é clara e detalhada, permitindo que qualquer desenvolvedor utilize a biblioteca facilmente.
* Testes: O projeto contém testes automatizados que garantem a qualidade e o funcionamento da solução.
* Esse desafio vai testar sua capacidade de criar soluções modulares, reutilizáveis e bem documentadas, aplicando conhecimentos de Laravel em um cenário real e prático.