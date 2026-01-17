<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lakeview FC | Member Portal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .bg-lakeview { background-color: #0056b3; }
        .text-lakeview { color: #0056b3; }
    </style>
</head>
<body class="bg-gray-100 font-sans">

    <nav class="bg-lakeview p-4 text-white text-center shadow-lg">
        <h1 class="text-2xl font-bold tracking-widest">LAKEVIEW FC</h1>
        <p class="text-xs italic">Est. 1978 | Official Portal</p>
    </nav>

    <div class="max-w-md mx-auto p-6">
        <div id="memberCard" class="bg-white rounded-xl shadow-md p-6 mb-6 border-t-4 border-blue-600">
            <h2 class="text-xl font-bold mb-4 text-gray-800">Membership Registration</h2>
            
            <form id="paymentForm" class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700">Full Name</label>
                    <input type="text" id="name" required class="w-full p-2 border rounded-md" placeholder="John Doe">
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700">M-Pesa Phone Number</label>
                    <input type="tel" id="phone" required class="w-full p-2 border rounded-md" placeholder="2547XXXXXXXX">
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-700">Select Tier</label>
                    <select id="amount" class="w-full p-2 border rounded-md">
                        <option value="1000">Regular Member - KES 1,000</option>
                        <option value="5000">VIP Member - KES 5,000</option>
                        <option value="100">Junior Member - KES 100</option>
                    </select>
                </div>
                
                <button type="submit" id="payButton" class="w-full bg-lakeview text-white font-bold py-3 rounded-lg hover:bg-blue-700 transition">
                    PAY VIA M-PESA STK PUSH
                </button>
            </form>
        </div>

        <div class="grid grid-cols-2 gap-4">
            <div class="bg-white p-4 rounded-lg shadow text-center">
                <p class="font-bold">Official Kit</p>
                <button class="text-lakeview text-sm underline">View Store</button>
            </div>
            <div class="bg-white p-4 rounded-lg shadow text-center">
                <p class="font-bold">Club News</p>
                <button class="text-lakeview text-sm underline">Read More</button>
            </div>
        </div>
    </div>

    <script>
        document.getElementById('paymentForm').addEventListener('submit', async (e) => {
            e.preventDefault();
            const btn = document.getElementById('payButton');
            btn.innerHTML = "Processing... Check Phone";
            btn.disabled = true;

            const payload = {
                phone: document.getElementById('phone').value,
                amount: document.getElementById('amount').value,
                name: document.getElementById('name').value
            };

            // This calls your backend API to trigger STK Push
            console.log("Initiating STK Push for:", payload);
            
            // In a live environment, you would use:
            // fetch('https://your-api.com/stkpush', { method: 'POST', body: JSON.stringify(payload) })
            
            alert("STK Push Sent! Enter your M-Pesa PIN on your phone to complete Lakeview FC Registration.");
        });
    </script>
</body>
</html>
