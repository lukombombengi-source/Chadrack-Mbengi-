# Chadrack-Mbengi-
Site opérant dans le domaine de l'immobilier 
<?php
session_start();
$conn = new mysqli("localhost", "root", "", "royal_invest");
if ($conn->connect_error) die("Erreur DB");

// ROUTER SIMPLE
$page = $_GET['page'] ?? 'home';

// REGISTER
if(isset($_POST['register'])){
$name = $_POST['name'];
$email = $_POST['email'];
$pass = password_hash($_POST['password'], PASSWORD_DEFAULT);
$conn->query("INSERT INTO users (name,email,password) VALUES ('$name','$email','$pass')");
echo "<script>alert('Compte créé');</script>";
}

// LOGIN
if(isset($_POST['login'])){
$email = $_POST['email'];
$pass = $_POST['password'];
$res = $conn->query("SELECT * FROM users WHERE email='$email'");
$user = $res->fetch_assoc();
if($user && password_verify($pass,$user['password'])){
$_SESSION['user']=$user;
}
}

// LOGOUT
if($page=='logout'){
session_destroy();
header("Location:index.php");
}

// ADD PROPERTY
if(isset($_POST['add_property'])){
$title=$_POST['title'];
$desc=$_POST['description'];
$price=$_POST['price'];
$uid=$_SESSION['user']['id'];
$conn->query("INSERT INTO properties (title,description,price,user_id) VALUES ('$title','$desc','$price','$uid')");
}

// APPROVE PROPERTY
if($page=='approve' && $_SESSION['user']['role']=='admin'){
$id=$_GET['id'];
$conn->query("UPDATE properties SET status='approved' WHERE id=$id");
}

// SEND MESSAGE
if(isset($_POST['send_msg'])){
$msg=$_POST['message'];
$uid=$_SESSION['user']['id'];
$conn->query("INSERT INTO messages (sender_id,message) VALUES ('$uid','$msg')");
}
?>

<!DOCTYPE html>
<html>
<head>
<title>Royal Invest Immobilier</title>
<style>
body{font-family:Arial;background:#f4f6f9;margin:0}
header{background:#0d2c6c;color:white;padding:15px}
a{color:white;margin-right:15px;text-decoration:none}
.container{padding:20px}
button{background:#d4af37;color:white;padding:8px;border:none}
.card{background:white;padding:15px;margin:10px 0;border-radius:5px}
</style>
</head>
<body>

<header>
👑 Royal Invest Immobilier
<?php if(isset($_SESSION['user'])): ?>
 | <a href="index.php?page=dashboard">Dashboard</a>
 | <a href="index.php?page=logout">Déconnexion</a>
<?php else: ?>
 | <a href="index.php?page=login">Connexion</a>
 | <a href="index.php?page=register">Inscription</a>
<?php endif; ?>
</header>

<div class="container">

<?php
// HOME
if($page=='home'){
echo "<h2>Biens disponibles</h2>";
$res=$conn->query("SELECT * FROM properties WHERE status='approved'");
while($row=$res->fetch_assoc()){
echo "<div class='card'>
<h3>{$row['title']}</h3>
<p>{$row['description']}</p>
<strong>{$row['price']}</strong>
</div>";
}
}

// REGISTER PAGE
if($page=='register'){ ?>
<h2>Inscription</h2>
<form method="POST">
<input name="name" placeholder="Nom" required><br><br>
<input name="email" type="email" placeholder="Email" required><br><br>
<input name="password" type="password" placeholder="Mot de passe" required><br><br>
<button name="register">S'inscrire</button>
</form>
<?php }

// LOGIN PAGE
if($page=='login'){ ?>
<h2>Connexion</h2>
<form method="POST">
<input name="email" type="email" placeholder="Email" required><br><br>
<input name="password" type="password" placeholder="Mot de passe" required><br><br>
<button name="login">Connexion</button>
</form>
<?php }

// DASHBOARD
if($page=='dashboard' && isset($_SESSION['user'])){
echo "<h2>Bienvenue ".$_SESSION['user']['name']."</h2>";

echo "<h3>Ajouter un bien</h3>";
?>
<form method="POST">
<input name="title" placeholder="Titre" required><br><br>
<textarea name="description" placeholder="Description"></textarea><br><br>
<input name="price" placeholder="Prix"><br><br>
<button name="add_property">Publier</button>
</form>

<h3>Messagerie</h3>
<form method="POST">
<textarea name="message" placeholder="Votre message"></textarea><br><br>
<button name="send_msg">Envoyer</button>
</form>

<?php
echo "<h3>Annonces en attente</h3>";
if($_SESSION['user']['role']=='admin'){
$res=$conn->query("SELECT * FROM properties WHERE status='pending'");
while($row=$res->fetch_assoc()){
echo "<div class='card'>
{$row['title']} 
<a style='color:blue' href='index.php?page=approve&id={$row['id']}'>Valider</a>
</div>";
}
}
}
?>

</div>
</body>
</html>
