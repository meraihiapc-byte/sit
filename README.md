# sit
sit
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>تسجيل الدخول - منصتي</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, sans-serif;
    }
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background-color: #f3f4f6;
    }
    .login-card {
      background: #ffffff;
      padding: 2rem;
      border-radius: 12px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
      width: 100%;
      max-width: 380px;
    }
    .login-card h2 {
      margin-top: 0;
      text-align: center;
      color: #111827;
    }
    .form-group {
      margin-bottom: 1rem;
    }
    .form-group label {
      display: block;
      margin-bottom: 0.4rem;
      font-size: 0.9rem;
      color: #374151;
    }
    .form-group input {
      width: 100%;
      padding: 0.7rem;
      border: 1px solid #d1d5db;
      border-radius: 8px;
      font-size: 1rem;
    }
    .form-group input:focus {
      outline: none;
      border-color: #2563eb;
    }
    .password-wrapper {
      position: relative;
    }
    .toggle-btn {
      position: absolute;
      left: 10px;
      top: 50%;
      transform: translateY(-50%);
      background: none;
      border: none;
      color: #2563eb;
      cursor: pointer;
      font-size: 0.85rem;
    }
    .submit-btn {
      width: 100%;
      padding: 0.75rem;
      background-color: #2563eb;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
    }
    .submit-btn:hover {
      background-color: #1d4ed8;
    }
    .message {
      margin-top: 1rem;
      text-align: center;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <div class="login-card">
    <h2>تسجيل الدخول</h2>
    <form id="loginForm">
      <div class="form-group">
        <label for="username">اسم المستخدم أو البريد</label>
        <input type="text" id="username" placeholder="أدخل اسم المستخدم" required>
      </div>

      <div class="form-group">
        <label for="password">كلمة المرور</label>
        <div class="password-wrapper">
          <input type="password" id="password" placeholder="••••••••" required>
          <button type="button" class="toggle-btn" id="togglePass">إظهار</button>
        </div>
      </div>

      <button type="submit" class="submit-btn">دخول</button>
      <div class="message" id="feedback"></div>
    </form>
  </div>

  <script>
    const passwordInput = document.getElementById('password');
    const toggleBtn = document.getElementById('togglePass');
    const loginForm = document.getElementById('loginForm');
    const feedback = document.getElementById('feedback');

    // زر إظهار وإخفاء كلمة المرور
    toggleBtn.addEventListener('click', () => {
      const isPassword = passwordInput.type === 'password';
      passwordInput.type = isPassword ? 'text' : 'password';
      toggleBtn.textContent = isPassword ? 'إخفاء' : 'إظهار';
    });

    // التحقق من المدخلات محلياً عند الإرسال
    loginForm.addEventListener('submit', (e) => {
      e.preventDefault(); // منع إعادة تحميل الصفحة
      const user = document.getElementById('username').value.trim();
      const pass = passwordInput.value;

      if (pass.length < 8) {
        feedback.style.color = '#dc2626';
        feedback.textContent = 'يجب أن تتكون كلمة المرور من 8 أحرف على الأقل.';
        return;
      }

      feedback.style.color = '#16a34a';
      feedback.textContent = `تم التحقق من النموذج بنجاح للمستخدم: ${user}`;
    });
  </script>

</body>
</html>
