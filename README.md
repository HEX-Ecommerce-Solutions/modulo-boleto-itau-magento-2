# Itaú Boleto — boleto registrado no Itaú

Módulo de pagamento por boleto bancário registrado no Banco Itaú, pela API Cash Management.

| Campo | Valor |
| --- | --- |
| Módulo | `HEX_ItauBoleto` |
| Versão | 1.0.0 |
| Método de pagamento | `itauboleto` |
| Banco/Adquirente | Banco Itaú (API Cash Management) |
| Compatibilidade | Magento_Sales, Magento_Payment, Magento_Checkout, Magento_Directory, Magento_Config |
| PHP | ≥ 7.4 |
| Licença | Comercial — ver LICENSE.txt |

## O que o módulo faz

- Registra o boleto no Itaú pela API Cash Management.
- Gera a linha digitável, o código de barras e o PDF do boleto; o PDF sai por controller próprio, com `dompdf`.
- Classe de pagamento `HEX\ItauBoleto\Model\Payment\ItauBoleto`.
- Título no checkout: "Pagar com Boleto Itau".
- Vem desabilitado por padrão (`active` = 0); precisa ser habilitado no admin.
- Autenticação OAuth2 com mTLS no endpoint `https://sts.itau.com.br/api/oauth/token`.
- Endpoints de produção: `https://api.itau.com.br/cash_management/v2/` e `https://secure.api.cloud.itau.com.br/boletoscash/v2/boletos`.
- Endpoint de sandbox: `https://devportal.itau.com.br/sandboxapi/cash_management_ext_v2/v2`.

## Como o pagamento é confirmado

A confirmação combina três disparos: cron horário mais observers de pedido e de credit memo. O cron consulta o status do título e, quando o boleto está pago, emite a invoice automaticamente no pedido.

## Requisitos

- PHP ≥ 7.4.
- Dependências Composer: `dompdf/dompdf ^3.1` e `openboleto/openboleto@dev`.
- Módulos Magento: Magento_Sales, Magento_Payment, Magento_Checkout, Magento_Directory, Magento_Config.

## Instalação

O código é entregue em pacote ZIP e copiado para `app/code/HEX/ItauBoleto/`. Depois, na raiz do Magento:

```bash
bin/magento module:enable HEX_ItauBoleto
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

## Configuração

Caminho no admin: Lojas → Configuração → Sales → Payment Methods → grupo "Itau Boleto - HEX Ecommerce".

| Campo no admin | O que é | Obrigatório? |
| --- | --- | --- |
| Enabled | Liga ou desliga o método de pagamento | Não |
| Title | Título exibido no checkout | Não |
| Client_id | Identificador do cliente na API do Itaú | Sim |
| Client_secret | Segredo do cliente na API do Itaú | Sim |
| Agência | Agência da conta beneficiária | Sim |
| Conta | Número da conta beneficiária | Sim |
| Dígito verificador | Dígito verificador da conta | Sim |
| Razão Social | Razão social do beneficiário | Sim |
| CNPJ | CNPJ do beneficiário | Sim |
| CEP | CEP do beneficiário | Sim |
| Endereço | Endereço do beneficiário | Sim |
| Cidade | Cidade do beneficiário | Sim |
| Estado | Estado do beneficiário | Sim |
| Arquivo KEY | Chave privada usada no mTLS | Sim |
| Arquivo CRT | Certificado público usado no mTLS | Sim |
| Days due | Prazo de vencimento do boleto, em dias | Não |
| Instruction | Instrução exibida no boleto | Não |
| Minimum Order Total | Valor mínimo do pedido para o método | Não |
| Maximum Order Total | Valor máximo do pedido para o método | Não |
| Applicable Countries | Países em que o método aparece | Não |
| Specific Countries | Países específicos, quando a aplicação é restrita | Não |
| Sort Order | Ordem de exibição entre os métodos | Não |

## Estorno e cancelamento

O módulo não traz estorno genérico. A baixa do boleto é manual, no banco ou no próprio PSP, e o reflexo no pedido precisa ser feito à mão no Magento. Não há reversão automática.

## Solução de problemas

- **Boleto não muda de status no pedido** → o cron horário não está rodando ou está falhando → verificar se o cron do Magento está ativo e se a tarefa de status do boleto aparece na agenda.
- **Erro de autenticação OAuth2** → `Client_id` ou `Client_secret` inválidos → conferir as credenciais no grupo de configuração do Itau Boleto.
- **Falha de mTLS / certificado inválido** → o Itaú exige mTLS no endpoint de token, e o arquivo KEY ou CRT está ausente, expirado ou não corresponde ao par → conferir os campos "Arquivo KEY" e "Arquivo CRT" e se o par é válido.
- **Boleto não é registrado** → dados do beneficiário incompletos (agência, conta, dígito, razão social, CNPJ, endereço) → conferir todos os campos cadastrais do beneficiário.
- **PDF do boleto não é gerado** → dependência `dompdf` ou `openboleto` ausente → rodar `composer install`.

## Licença e suporte

Uso comercial proprietário; o texto da licença está em LICENSE.txt. Suporte: contato@hexcommerce.com.br.
