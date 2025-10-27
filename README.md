<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Информация о гостиницах</title>
    <style>
        /* "Обратите внимание на форматирование текста, размер и тип шрифта" */
        body {
            font-family: Arial, sans-serif;
            font-size: 16px;
            background-color: #fdfdfd;
        }

        h2 {
            text-align: center;
            font-family: 'Times New Roman', Times, serif;
        }

        table {
            width: 80%;
            margin: 0 auto;
            border-collapse: collapse; /* Убираем двойные рамки */
        }

        th, td {
            /* "Самостоятельно выберите толщину рамки" -> выбрана 2px */
            border: 2px solid black;
            padding: 10px;
            text-align: left;
            /* Выравнивание по верхнему краю для ячеек, объединенных по вертикали */
            vertical-align: top; 
        }

        thead th {
            background-color: #f0f0f0;
            text-align: center;
            font-weight: bold;
        }

        /* "Выделите сведения, относящиеся к разным гостиницам, разной заливкой"
         Мы используем классы для каждой строки, принадлежащей отелю.
        */
        .hotel-cosmos {
            background-color: #e6f7ff; /* Светло-голубой */
        }

        .hotel-akademicheskaya {
            background-color: #f0fff0; /* Светло-зеленый (Медовая дыня) */
        }

        .hotel-leningradskaya {
            background-color: #fffacd; /* Лимонно-кремовый */
        } 
        hr {
    width: 100%;
    margin-left: 0;
    margin-right: 0;
}
    </style>
</head>
<body> 

    <h2>Участники конференции</h2>

    <table>
        <thead>
            <tr>
                <th>№п/п</th>
                <th>Ф.И.О.</th>
                <th>Гостиница</th>
                <th>Тип номера</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td>Иванов Иван Иванович</td>
                <td>Космос</td> 
                <td>Люкс одноместный</td>
            </tr>
            <tr>
                <td>2</td>
                <td>Петров Иван Петрович</td>
                <td>Космос</td>
                <td>Люкс двухместный</td>
            </tr>
            <tr>
                <td>3</td>
                <td>Мюнхгаузен Карл Фридрих Иероним</td>
                <td>Академическая</td> <td>Одноместный</td> </tr>
        </tbody>
    </table>

    <hr class="full-width">

    <h2>Характеристики гостиниц</h2>

    <table>
        <thead>
            <tr>
                <th>Название</th>
                <th>Адрес</th>
                <th>Тип номера</th>
                <th>Цена за день</th>
            </tr>
        </thead>
        <tbody>
            <tr class="hotel-cosmos">
                <td rowspan="2">Космос</td>
                <td rowspan="2">Пр. Мира, д. 4</td>
                <td>Люкс одноместный</td>
                <td>$150</td>
            </tr>
            <tr class="hotel-cosmos">
                <td>Люкс двухместный</td>
                <td>$250</td>
            </tr>

            <tr class="hotel-akademicheskaya">
                <td rowspan="2">Академическая</td>
                <td rowspan="2">Профсоюзная, д. 15</td>
                <td>Одноместный</td>
                <td>$80</td>
            </tr>
            <tr class="hotel-akademicheskaya">
                <td>Одноместный</td>
                <td>$50</td>
            </tr>

            <tr class="hotel-leningradskaya">
                <td>Ленинградская</td>
                <td>Комсомольская пл., д. 3</td>
                <td>Четырехместный</td>
                <td>$50</td>
            </tr>
        </tbody>
    </table>
    
    <hr class="full-width">
    
    <h2>Задание 10</h2>
    
    <table>
        <tr>
            <td colspan="5">[№ 1]</td>
        </tr>

        <tr>
            <td rowspan="3">[№ 2]</td> 
            
            <td>[№ 3]</td> 
            
            <td rowspan="3">[№ 4]</td>
            
            <td>[№ 5]</td>
            
            <td>[№ 6]</td>
        </tr>

        <tr>
            <td rowspan="3">[№ 11]</td> 
            
            <td rowspan="3">[№ 13]</td>
            
            <td>[№ 7]</td>
        </tr>

        <tr>
            <td>[№ 8]</td>
        </tr>
        
        <tr>
            <td>[№ 10]</td>
            
            <td>[№ 12]</td>
            
            <td>[№ 9]</td>
        </tr>

    </table>
<hr class="full-width">
<h2>Задание 11</h2>
<table border="1" cellpadding="0" cellspacing="0" style="width: 400px; height: 400px; table-layout: fixed;">
    <tr>
        <td colspan="8">15</td>
    </tr>

    <tr>
        <td rowspan="6" colspan="1">14</td>
        
        <td colspan="6">10</td>
        
        <td rowspan="7" colspan="1">13</td>
    </tr>

    <tr>
        <td colspan="4">8</td>
        
        <td rowspan="4" colspan="1">12</td>
        
        <td colspan="1"></td>
    </tr>

    <tr>
        <td rowspan="4" colspan="1">6</td>
        
        <td rowspan="2" colspan="1">4</td>
        
        <td colspan="2">3</td>
        
        <td rowspan="3" colspan="1">5</td>
    </tr>

    <tr>
        <td>1</td>
        
        <td>2</td>
    </tr>

    <tr>
        <td colspan="3">7</td>
    </tr>

    <tr>
        <td colspan="5">9</td>
    </tr>

    <tr>
        <td></td>
        
        <td colspan="7">11</td>
    </tr>
</table>



</body>
</html>
