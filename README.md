<p align="center"><img src="logo.png" alt="Logotipo do Radar ML" width="120"></p>

# Radar ML

Ferramenta de uso próprio para planejar vendas no Mercado Livre. Roda localmente, no computador do
titular da conta, e é usada apenas por ele.

## O que faz

Antes de comprar estoque, o Radar ML ajuda a responder três perguntas: o que vender, a que preço e com
qual margem. Para isso ele consulta dados públicos do Mercado Livre e calcula o resultado esperado de
cada produto.

- **Tendências de busca**: os termos mais procurados, no site todo ou por categoria.
- **Mais vendidos por categoria**: os produtos em destaque em cada categoria.
- **Catálogo**: preços praticados para um produto.
- **Custos de venda**: a tarifa de venda de cada categoria e tipo de anúncio.

Com essas informações e o custo de compra informado pelo usuário, a ferramenta calcula margem, retorno e
preço de equilíbrio por unidade, e monta um plano de compra dentro do capital disponível.

## Como usa a API do Mercado Livre

- **Somente leitura.** Não publica, altera nem pausa anúncios, e não responde perguntas ou mensagens.
- **Somente a conta do titular.** Não acessa dados de outros usuários.
- **Uso interno.** Não é oferecida a terceiros nem tem usuários além do titular.
- **Volume baixo.** As consultas acontecem apenas quando o titular inicia uma análise.

## Dados

Os resultados ficam em um banco de dados local, no computador do titular. Nenhuma informação obtida pela
API é compartilhada ou revendida.
