# Agro-do-amanhã
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agro do Amanhã | Inovação no Campo</title>
    <style>
        /* Estilos Gerais */
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: #f4f7f6; color: #333; line-height: 1.6; }

        /* Cabeçalho */
        header {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://unsplash.com');
            background-size: cover;
            background-position: center;
            height: 60vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
            padding: 20px;
        }

        header h1 { font-size: 3.5rem; margin-bottom: 10px; text-transform: uppercase; letter-spacing: 2px; }
        header p { font-size: 1.2rem; max-width: 600px; }

        /* Seção de Destaques */
        .container { max-width: 1100px; margin: -50px auto 50px; padding: 0 20px; }
        
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 25px; }
        
        .card {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            border-top: 5px solid #2ecc71;
            transition: transform 0.3s;
        }

        .card:hover { transform: translateY(-10px); }
        .card h3 { color: #27ae60; margin-bottom: 15px; }

        /* Rodapé */
        footer { background: #2c3e50; color: white; text-align: center; padding: 40px 0; margin-top: 40px; }
        .btn {
            display: inline-block;
            margin-top: 20px;
            padding: 10px 25px;
            background: #2ecc71;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <header>
        <h1>Agro do Amanhã</h1>
        <p>Conectando tecnologia, sustentabilidade e produtividade para alimentar o futuro.</p>
    </header>

    <div class="container">
        <div class="grid">
            <div class="card">
                <h3>Monitoramento via Drone</h3>
                <p>Análise de safra em tempo real com mapeamento multiespectral para identificar pragas e deficiências nutricionais.</p>
            </div>
            <div class="card">
                <h3>IA e Big Data</h3>
                <p>Algoritmos que prevêem a melhor janela de plantio e colheita, otimizando o uso de recursos hídricos e insumos.</p>
            </div>
            <div class="card">
                <h3>Maquinário Autônomo</h3>
                <p>Tratores e colheitadeiras controlados via GPS com precisão milimétrica, reduzindo desperdícios e custos operacionais.</p>
            </div>
        </div>
        
        <div style="text-align: center; margin-top: 50px;">
            <h2>Pronto para a revolução digital?</h2>
            <a href="#" class="btn">Saiba Mais sobre as Tecnologias</a>
        </div>
    </div>

    <footer>
        <p>&copy; 2024 Agro do Amanhã - Cultivando Inteligência.</p>
    </footer>

</body>
</html>
