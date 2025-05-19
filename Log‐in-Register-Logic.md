Login old accounts and register new accounts into the Gamr database. 
  Uses login.php and register.php, (See PHP Documentation), to accept a username and password.

Login logic

RetrofitClient.apiService.loginUser(username, password)
    .enqueue(object : Callback<GenericResponse> {
        override fun onResponse(call: Call<GenericResponse>, response: Response<GenericResponse>) {
            val res = response.body()
            if (res?.status == "success") {
                res.user_id?.let { userId ->
                    val prefs = requireActivity().getSharedPreferences("user_session", Context.MODE_PRIVATE)
                    prefs.edit().putInt("user_id", userId).apply()
                }
            }
        }
    })


Register logic

$username = $_POST['username'] ?? '';
$password = $_POST['password'] ?? '';

if (empty($username) || empty($password)) {
    echo json_encode(["status" => "error", "message" => "Missing fields"]);
    exit;
}

$check = $conn->prepare("SELECT * FROM users WHERE username = ?");
$check->bind_param("s", $username);
$check->execute();
$result = $check->get_result();

if ($result->num_rows > 0) {
    echo json_encode(["status" => "error", "message" => "Username already exists"]);
} else {
    $insert = $conn->prepare("INSERT INTO users (username, password) VALUES (?,?)");
    $insert->bind_param("ss", $username, $password);
    $insert->execute();
    echo json_encode(["status" => "success", "user_id" => $insert->insert_id]);
}
