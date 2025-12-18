Aqui está um exemplo de um site web responsivo para agendamento em um pet shop. A aplicação permite que o usuário visualize sua agenda de atendimentos, adicione novos agendamentos e remova agendamentos existentes. Vamos utilizar HTML, CSS e JavaScript para criar essa aplicação.

Estrutura de Arquivos

1. `index.html`
2. `styles.css`
3. `script.js`

1. `index.html`

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agendamento Pet Shop</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <h1>Agendamento Pet Shop</h1>
        
        <div class="form-container">
            <input type="text" id="petName" placeholder="Nome do Pet" required>
            <input type="text" id="tutorName" placeholder="Nome do Tutor" required>
            <input type="datetime-local" id="appointmentTime" required>
            <select id="service">
                <option value="" disabled selected>Selecione o Serviço</option>
                <option value="banho">Banho</option>
                <option value="tosa">Tosa</option>
                <option value="consulta">Consulta Veterinária</option>
            </select>
            <button id="addAppointment">Adicionar Agendamento</button>
        </div>

        <h2>Agenda de Atendimentos</h2>
        <ul id="appointmentList"></ul>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

 2. `styles.css`

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    margin: 0;
    padding: 0;
}

.container {
    width: 90%;
    max-width: 600px;
    margin: auto;
    background: white;
    border-radius: 8px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
    padding: 20px;
}

h1, h2 {
    text-align: center;
}

.form-container {
    display: flex;
    flex-direction: column;
}

input, select, button {
    margin: 10px 0;
    padding: 10px;
    border-radius: 4px;
    border: 1px solid #ccc;
}

button {
    background-color: #28a745;
    color: white;
    border: none;
    cursor: pointer;
}

button:hover {
    background-color: #218838;
}

ul {
    list-style-type: none;
    padding: 0;
}

li {
    padding: 10px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border: 1px solid #ccc;
    margin-bottom: 10px;
    border-radius: 4px;
    background-color: #fafafa;
}

li button {
    background-color: #dc3545;
}

li button:hover {
    background-color: #c82333;
}
```

3. `script.js`

```javascript
document.getElementById('addAppointment').addEventListener('click', function() {
    const petName = document.getElementById('petName').value;
    const tutorName = document.getElementById('tutorName').value;
    const appointmentTime = new Date(document.getElementById('appointmentTime').value).toLocaleString();
    const service = document.getElementById('service').value;

    if (petName && tutorName && appointmentTime && service) {
        const appointmentList = document.getElementById('appointmentList');

        const li = document.createElement('li');
        li.textContent = `${petName} - ${tutorName} - ${appointmentTime} - ${service}`;
        
        const removeButton = document.createElement('button');
        removeButton.textContent = 'Remover';
        removeButton.addEventListener('click', function() {
            appointmentList.removeChild(li);
        });

        li.appendChild(removeButton);
        appointmentList.appendChild(li);

        // Limpa os campos após o agendamento
        document.getElementById('petName').value = '';
        document.getElementById('tutorName').value = '';
        document.getElementById('appointmentTime').value = '';
        document.getElementById('service').selectedIndex = 0; // Reseta o select
    } else {
        alert("Por favor, preencha todos os campos.");
    }
});
```

 Como Usar a Aplicação

1. *lCriar um Agendamento: Preencha os campos "Nome do Pet", "Nome do Tutor", escolha a data/hora e selecione o serviço desejado. Clique em "Adicionar Agendamento".
2. Visualizar a Agenda: Os agendamentos serão listados na seção inferior, mostrando informações resumidas.
3. Remover um Agendamento: Clique no botão "Remover" ao lado do agendamento desejado para excluí-lo da lista.

Para Executar o Site

1. Crie uma pasta no seu computador e adicione os três arquivos (HTML, CSS, JS).
2. Abra o `index.html` em um navegador web.

Essa aplicação é responsiva e deve se adaptar a diferentes tamanhos de tela, proporcionando uma experiência de usuário otimizada tanto em dispositivos móveis quanto em desktops. Se precisar de mais recursos ou funcionalidades adicionais, fique à vontade para perguntar!
