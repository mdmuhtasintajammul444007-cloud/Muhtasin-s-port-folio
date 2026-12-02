Muhtasin's portfolio..
# Muhtasin-s-port-folio
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Muhtasin Tajammul | Student Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: radial-gradient(circle at top left, #1e1b4b, #0f172a 55%, #020617);
      padding: 20px;
      color: #f8fafc;
      overflow-x: hidden;
    }

    /* Ambient Glowing Blobs */
    body::before,
    body::after {
      content: '';
      position: fixed;
      width: 320px;
      height: 320px;
      border-radius: 50%;
      filter: blur(110px);
      z-index: 0;
      pointer-events: none;
    }

    body::before {
      background: rgba(99, 102, 241, 0.35);
      top: 10%;
      left: 15%;
    }

    body::after {
      background: rgba(236, 72, 153, 0.25);
      bottom: 10%;
      right: 15%;
    }

    .card {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 650px;
      background: rgba(30, 41, 59, 0.55);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 24px;
      padding: 36px 32px;
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.6);
      animation: fadeUp 0.7s ease-out;
    }

    @keyframes fadeUp {
      from {
        opacity: 0;
        transform: translateY(24px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .header {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      margin-bottom: 28px;
    }

    .avatar {
      width: 82px;
      height: 82px;
      border-radius: 50%;
      background: linear-gradient(135deg, #6366f1, #ec4899);
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 28px;
      font-weight: 700;
      letter-spacing: 1px;
      color: #ffffff;
      box-shadow: 0 0 25px rgba(99, 102, 241, 0.5);
      margin-bottom: 14px;
      border: 3px solid rgba(255, 255, 255, 0.2);
    }

    .header h1 {
      font-size: 24px;
      font-weight: 700;
      background: linear-gradient(to right, #ffffff, #cbd5e1);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 4px;
    }

    .header p {
      font-size: 13px;
      color: #94a3b8;
      letter-spacing: 0.5px;
      text-transform: uppercase;
    }

    .table-wrapper {
      overflow: hidden;
      border-radius: 16px;
      border: 1px solid rgba(255, 255, 255, 0.08);
      background: rgba(15, 23, 42, 0.45);
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    tr {
      border-bottom: 1px solid rgba(255, 255, 255, 0.07);
      transition: background 0.25s ease, transform 0.2s ease;
    }

    tr:last-child {
      border-bottom: none;
    }

    tr:hover {
      background: rgba(99, 102, 241, 0.12);
    }

    th,
    td {
      padding: 16px 20px;
      text-align: left;
      font-size: 15px;
    }

    th {
      width: 34%;
      color: #94a3b8;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    td {
      color: #f1f5f9;
      font-weight: 500;
    }

    .icon {
      width: 18px;
      height: 18px;
      color: #818cf8;
      flex-shrink: 0;
    }

    .roll-badge {
      display: inline-block;
      background: linear-gradient(135deg, rgba(99, 102, 241, 0.25), rgba(168, 85, 247, 0.25));
      border: 1px solid rgba(129, 140, 248, 0.4);
      color: #c7d2fe;
      padding: 4px 14px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 14px;
      letter-spacing: 0.5px;
    }

    .fb-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      text-decoration: none;
      background: linear-gradient(135deg, #2563eb, #1d4ed8);
      color: #ffffff;
      padding: 8px 16px;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 500;
      box-shadow: 0 4px 15px rgba(37, 99, 235, 0.35);
      transition: all 0.25s ease;
    }

    .fb-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(37, 99, 235, 0.55);
      background: linear-gradient(135deg, #3b82f6, #2563eb);
    }

    .actions {
      margin-top: 24px;
      display: flex;
      justify-content: flex-end;
    }

    .copy-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(255, 255, 255, 0.08);
      color: #e2e8f0;
      border: 1px solid rgba(255, 255, 255, 0.14);
      padding: 10px 18px;
      border-radius: 12px;
      font-size: 14px;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .copy-btn:hover {
      background: rgba(255, 255, 255, 0.15);
      border-color: rgba(255, 255, 255, 0.28);
      transform: translateY(-1px);
    }

    /* Toast Notification */
    .toast {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: #10b981;
      color: #ffffff;
      padding: 10px 22px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: 500;
      box-shadow: 0 10px 25px rgba(16, 185, 129, 0.4);
      opacity: 0;
      pointer-events: none;
      transition: all 0.3s ease;
      z-index: 100;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    @media (max-width: 560px) {
      .card {
        padding: 26px 18px;
      }

      tr {
        display: flex;
        flex-direction: column;
        padding: 12px 16px;
      }

      th,
      td {
        width: 100%;
        padding: 4px 0;
      }

      th {
        font-size: 13px;
      }

      td {
        font-size: 15px;
      }
    }
  </style>
</head>
<body>

  <div class="card">
    <div class="header">
      <div class="avatar">MT</div>
      <h1>Muhtasin Tajammul</h1>
      <p>Student Portfolio</p>
    </div>

    <div class="table-wrapper">
      <table>
        <tbody>
          <tr>
            <th>
              <svg class="icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
              </svg>
              Full Name
            </th>
            <td>Muhtasin Tajammul</td>
          </tr>
          <tr>
            <th>
              <svg class="icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M7 20l4-16m2 16l4-16M6 9h14M4 15h14" />
              </svg>
              Roll Number
            </th>
            <td><span class="roll-badge">430</span></td>
          </tr>
          <tr>
            <th>
              <svg class="icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
              </svg>
              College
            </th>
            <td>Rajshahi Cantonment Public School and College</td>
          </tr>
          <tr>
            <th>
              <svg class="icon" fill="currentColor" viewBox="0 0 24 24">
                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" />
              </svg>
              Social Profile
            </th>
            <td>
              <a href="https://www.facebook.com/share/1CRvvdQtvv/" target="_blank" rel="noopener noreferrer" class="fb-btn">
                Connect on Facebook
                <svg width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                </svg>
              </a>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <div class="actions">
      <button class="copy-btn" onclick="copyDetails()">
        <svg width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
        </svg>
        Copy Details
      </button>
    </div>
  </div>

  <div id="toast" class="toast">Portfolio details copied to clipboard!</div>

  <script>
    function copyDetails() {
      const text = `Name: Muhtasin Tajammul\nRoll: 430\nCollege: Rajshahi Cantonment Public School and College\nFacebook: https://www.facebook.com/share/1CRvvdQtvv/`;
      navigator.clipboard.writeText(text).then(() => {
        const toast = document.getElementById('toast');
        toast.classList.add('show');
        setTimeout(() => {
          toast.classList.remove('show');
        }, 2500);
      });
    }
  </script>

</body>
</html>
