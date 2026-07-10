# calculator
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Grade Calculator</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f5f5f5;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    width:700px;
    background:#8d8d8d;
    padding:50px;
    border-radius:10px;
}

h1{
    font-size:50px;
    margin-bottom:15px;
    color:#222;
}

h2{
    font-size:35px;
    margin-bottom:20px;
    color:#222;
}

label{
    display:block;
    font-size:22px;
    margin-bottom:10px;
}

input{
    width:100%;
    padding:15px;
    font-size:20px;
    border:none;
    border-radius:8px;
    margin-bottom:30px;
}

button{
    display:block;
    margin:auto;
    padding:15px 40px;
    font-size:20px;
    border:none;
    border-radius:8px;
    background:#e63946;
    color:white;
    cursor:pointer;
}

button:hover{
    background:#c82333;
}
</style>

</head>

<body>

<div class="container">

    <h1>Grade Calculator</h1>

    <h2 id="grade">Grade: ?</h2>

    <label>Mark(s)</label>

    <input
        type="number"
        id="marks"
        min="0"
        max="100"
        placeholder="Enter your mark(s)"
    >

    <button onclick="calculateGrade()">Calculate</button>

</div>

<script>

function calculateGrade(){

    let mark = Number(document.getElementById("marks").value);

    if(mark < 0 || mark > 100){
        document.getElementById("grade").innerHTML = "Invalid! Enter marks between 0 and 100.";
        return;
    }

    let result;

    if(mark >= 95){
        result = "A+";
    }
    else if(mark >= 90){
        result = "A";
    }
    else if(mark >= 85){
        result = "A-";
    }
    else if(mark >= 80){
        result = "B";
    }
    else if(mark >= 75){
        result = "C";
    }
    else if(mark >= 60){
        result = "D";
    }
    else{
        result = "F";
    }

    document.getElementById("grade").innerHTML = "Grade: " + result;

}

</script>

</body>
</html>
