<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Como Fazer a Sua Primeira Venda | E-book</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #f5f5f5;
            color: #333;
            line-height: 1.6;
        }

        /* Cabeçalho */
        header {
            background-color: #1E88E5;
            color: white;
            text-align: center;
            padding: 20px 15px;
            position: sticky;
            top: 0;
            z-index: 10;
        }

        header h1 {
            font-size: 1.6rem;
            margin-bottom: 5px;
        }

        header p {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        /* Botão WhatsApp flutuante */
        .whatsapp-btn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #25D366;
            padding: 15px;
            border-radius: 50%;
            box-shadow: 0 2px 8px rgba(0,0,0,0.2);
            z-index: 20;
        }

        .whatsapp-btn img {
            width: 30px;
            height: 30px;
        }

        /* Seção da Capa */
        .capa-section {
            text-align: center;
            padding: 30px 15px;
            margin-top: 10px;
        }

        .capa-img {
            width: 80%;
            max-width: 300px;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            margin-bottom: 20px;
            border: 3px solid white;
        }

        .preco {
            font-size: 2.2rem;
            font-weight: bold;
            color: #FF9800;
            margin: 15px 0;
            text-shadow: 0 1px 2px rgba(0,0,0,0.1);
        }

        .btn-comprar {
            display: inline-block;
            background-color: #FF9800;
            color: white;
            padding: 15px 30px;
            border-radius: 5px;
            text-decoration: none;
            font-size: 1.1rem;
            font-weight: bold;
            transition: background-color 0.3s, transform 0.2s;
            margin-bottom: 10px;
        }

        .btn-comprar:hover {
            background-color: #e68900;
            transform: scale(1.05);
        }

        .em-destaque {
            font-size: 0.9rem;
            color: #666;
            font-weight: bold;
        }

        /* Seção de Benefícios */
        .beneficios-section {
            background-color: white;
            padding: 30px 15px;
            margin: 20px 15px;
            border-radius: 8px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }

        .beneficios-section h2 {
            color: #1E88E5;
            font-size: 1.4rem;
            margin-bottom: 20px;
            text-align: center;
            border-bottom: 2px solid #FF9800;
            padding-bottom: 10px;
        }

        .beneficios-section ul {
            list-style: none;
        }

        .beneficios-section li {
            margin-bottom: 15px;
            padding-left: 25px;
            position: relative;
            font-size: 1rem;
        }

        .beneficios-section li::before {
            content: "✓";
            color: #1E88E5;
            font-weight: bold;
            position: absolute;
            left: 0;
            font-size: 1.2rem;
        }

        /* Seção de Sumário */
        .sumario-section {
            padding: 0 15px;
            margin-bottom: 30px;
        }

        .sumario-section h2 {
            color: #1E88E5;
            font-size: 1.4rem;
            margin-bottom: 20px;
            text-align: center;
            border-bottom: 2px solid #FF9800;
            padding-bottom: 10px;
            display: inline-block;
        }

        .sumario-conteiner {
            text-align: center;
        }

        .sumario-lista {
            background-color: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
            margin: 0 15px;
            text-align: left;
            font-size: 0.95rem;
            line-height: 1.8;
        }

        /* Seção de Garantia */
        .garantia-section {
            background-color: #1E88E5;
            color: white;
            text-align: center;
            padding: 25px 15px;
            margin: 20px 15px;
            border-radius: 8px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }

        .garantia-section h3 {
            font-size: 1.3rem;
            margin-bottom: 10px;
        }

        /* Seção de Pagamento */
        #pagamento {
            background-color: white;
            margin: 30px 15px;
            border-radius: 8px;
            padding: 30px 15px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }

        #pagamento h2 {
            color: #1E88E5;
            font-size: 1.4rem;
            margin-bottom: 20px;
        }

        .link-pagamento {
            text-align: center;
            margin: 20px 0;
            font-size: 0.95rem;
            color: #333;
            line-height: 1.8;
        }

        /* Rodapé */
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 20px 15px;
            font-size: 0.9rem;
            margin-top: 30px;
        }

        footer p {
            margin-bottom: 5px;
        }
    </style>
</head>
<body>
    <!-- Botão WhatsApp Flutuante -->
    <a href="https://wa.me/5516999999999" target="_blank" class="whatsapp-btn">
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp">
    </a>

    <!-- Cabeçalho -->
    <header>
        <h1>Como Fazer a Sua Primeira Venda</h1>
        <p>Guia prático para transformar sua ideia em dinheiro</p>
    </header>

    <!-- Seção da Capa -->
    <section class="capa-section">
        <img src="capa-ebook.jpg" alt="Capa do E-book Como Fazer a Sua Primeira Venda" class="capa-img">
        <p>Do planejamento à transação – sem complicações!</p>
        <div class="preco">Apenas R$ 27,00</div>
        <a href="#pagamento" class="btn-comprar">QUERO COMPRAR AGORA</a>
        <p class="em-destaque">Envio imediato após confirmação!</p>
    </section>

    <!-- Seção de Benefícios -->
    <section class="beneficios-section">
        <h2>O que você vai aprender</h2>
        <ul>
            <li>Definir o produto/serviço ideal para começar</li>
            <li>Encontrar seus primeiros clientes com facilidade</li>
            <li>Escolher a melhor forma de venda e pagamento</li>
            <li>Preparar tudo para a transação sem erros</li>
            <li>Comunicar-se com potenciais clientes</li>
            <li>Transformar interessados em compradores</li>
            <li>Construir relacionamentos para vendas futuras</li>
        </ul>
    </section>

    <!-- Seção de Sumário -->
    <section class="sumario-section">
        <div class="sumario-conteiner">
            <h2>Conteúdo completo do e-book</h2>
        </div>
        <p style="text-align: center; margin-bottom: 15px;">10 capítulos práticos + checklist exclusivo:</p>
        <div class="sumario-lista">
            1. Introdução: Por que a primeira venda é tão importante?<br>
            2. Passo 1 – Defina o que você vai vender<br>
            3. Passo 2 – Conheça quem vai comprar<br>
            4. Passo 3 – Escolha o melhor jeito de vender<br>
            5. Passo 4 – Prepare tudo para a transação<br>
            6. Passo 5 – Conecte-se com potenciais clientes<br>
            7. Passo 6 – Realize a primeira venda<br>
            8. Passo 7 – Acompanhe e fortaleça o relacionamento<br>
            9. Dicas para não errar e crescer<br>
            10. Checklist final para a sua primeira venda
        </div>
    </section>

    <!-- Seção de Garantia -->
    <section class="garantia-section">
        <h3>Garantia de Satisfação de 7 Dias</h3>
        <p>Se você não achar o conteúdo útil para fazer a sua primeira venda, devolvemos 100% do seu dinheiro – sem perguntas!</p>
    </section>

    <!-- Seção de Pagamento -->
    <section id="pagamento" class="capa-section">
        <h2>Como Comprar</h2>
        <p>Escolha uma forma de pagamento:</p>
        <a href="https://mercadopago.com.br/link-do-seu-produto" target="_blank" class="btn-comprar">PAGAR VIA MERCADO PAGO</a>
        <a href="https://nubank.com.br/pagar/xxx" target="_blank" class="btn-comprar">PAGAR VIA PIX</a>
        <div class="link-pagamento">
            Após o pagamento, envie o comprovante para <strong>(16) 99999-9999</strong> (WhatsApp)<br>
            Você receberá o e-book em PDF em até 1 hora!
        </div>
    </section>

    <!-- Rodapé -->
    <footer>
        <p>E-book "Como Fazer a Sua Primeira Venda" | Por Dola</p>
        <p>Local: Taquaritinga - SP | Contato: contato@primeiravenda.com.br</p>
        <p>© 2026 - Todos os direitos reservados</p>
    </footer>
</body>
</html>
