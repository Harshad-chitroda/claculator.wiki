Welcome to the claculator wiki!
<!DOCTYPE html>
<html lang="en">

<head>

    <title>calculator</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <style>
        button {
            width: 45px;
            height: 45px;
            margin: 3px;

        }
    </style>

</head>

<body>
    <div class="container border col-sm-2 pt-3 mt-5">

        <input type="text" class="container-flueid col-sm-12 pt-1 mt-2" id="display" readonly>

        <div class=" container-flueid  col-sm-12 p-2 m-2">

            <button class="  btn-lg p-2 m-2"
                onclick=" currentDisplay = ''; document.querySelector('#display').value = currentDisplay">c</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +' 1'; document.querySelector('#display').value = currentDisplay">1</button>

            <button class=" p-2 m-2"
                onclick="currentDisplay = currentDisplay +'2'; document.querySelector('#display').value = currentDisplay">2</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'+'; document.querySelector('#display').value = currentDisplay">+</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'3'; document.querySelector('#display').value = currentDisplay">3</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'4'; document.querySelector('#display').value = currentDisplay">4</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'-'; document.querySelector('#display').value = currentDisplay">-</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'5'; document.querySelector('#display').value = currentDisplay">5</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'6'; document.querySelector('#display').value = currentDisplay">6</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'*'; document.querySelector('#display').value = currentDisplay">*</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'7'; document.querySelector('#display').value = currentDisplay">7</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'8'; document.querySelector('#display').value = currentDisplay">8</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'/'; document.querySelector('#display').value = currentDisplay">/</button>


            <button class=" p-2 m-2" onclick="let result = eval(currentDisplay); currentDisplay = result;
                document.querySelector('#display').value = result">=</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'9'; document.querySelector('#display').value = currentDisplay">9</button>

            <div class="col-sm-12 p-2 " style="margin-left: 10px;">

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'0'; document.querySelector('#display').value = currentDisplay">0</button>

            <button class=" p-2 m-2"
                onclick=" currentDisplay = currentDisplay +'.'; document.querySelector('#display').value = currentDisplay">.</button>
            </div>
        </div>
    </div>
</body>

</html>