<!DOCTYPE html>
<html>
<head>
    <title>Логическое "И НЕ"</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 500px;
            margin: 50px auto;
            padding: 20px;
        }
        .container {
            background: #f5f5f5;
            padding: 30px;
            border-radius: 8px;
            text-align: center;
        }
        .input-group {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            justify-content: center;
        }
        input {
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
            width: 80px;
            text-align: center;
        }
        button {
            padding: 12px 24px;
            background: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }
        .result {
            margin-top: 20px;
            padding: 20px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 18px;
            color: #000000;
        }
        .true {
            color: #35c628;
        }
        .false {
            color: #b92119;
        }
        .result-value {
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Логическое "И НЕ"</h1>
        <div class="input-group">
            <input type="text" id="inputA" placeholder="true/false">
            <input type="text" id="inputB" placeholder="true/false">
            <button onclick="calculateAndNot()">Вычислить</button>
        </div>
        <div id="result" class="result"></div>
    </div>

    <script>
        function andNot(a, b) {
            return a && !b;
        }

        function calculateAndNot() {
            const inputA = document.getElementById('inputA');
            const inputB = document.getElementById('inputB');
            const resultDiv = document.getElementById('result');
            
            const a = inputA.value.toLowerCase() === 'true';
            const b = inputB.value.toLowerCase() === 'true';
            
            if (inputA.value.toLowerCase() !== 'true' && inputA.value.toLowerCase() !== 'false' ||
                inputB.value.toLowerCase() !== 'true' && inputB.value.toLowerCase() !== 'false') {
                resultDiv.innerHTML = 'Введите true или false';
                resultDiv.className = 'result false';
                return;
            }
            
            const result = andNot(a, b);
            resultDiv.innerHTML = `Результат: <span class="result-value ${result}">${result}</span>`;
        }
    </script>
</body>
</html>
