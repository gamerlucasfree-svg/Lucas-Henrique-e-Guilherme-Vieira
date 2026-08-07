# Lucas-Henrique-e-Guilherme-Vieira
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Tela de Cadastro</title>
</head>

<body>
  <main>
    <section>
      <div>
        <h1>Crie sua conta</h1>
        <p>Rápido, seguro e elegante.</p>
      </div>

      <form>
        <div >
          <label><span>Nome</span><input type="text" name="name" required></label>
          <label><span>Email</span><input type="email" name="email" required></label>
          <label><span>Senha</span><input type="password" name="password" required minlength="8"></label>
          <label><span>Confirmar senha</span><input type="password" name="confirmPassword" required minlength="8"></label>
          <label><span>Data de nascimento</span><input type="date" name="dob"></label>
          <label><span>Telefone</span><input type="tel" name="phone"></label>
        </div>

        <label class="terms"><input type="checkbox" name="terms" required> Aceito os termos de uso</label>

        <button type="submit" class="btn">Criar Conta</button>
        <div id="formMessage" class="message" aria-live="polite"></div>
      </form>
    </section>
  </main>
</body>
</html>
