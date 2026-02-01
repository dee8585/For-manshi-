# For-manshi-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Proposal</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 50px;
        }
        button {
            font-size: 20px;
            padding: 10px 20px;
            margin: 10px;
            cursor: pointer;
            position: relative;
        }
        #yesBtn {
            background-color: #4CAF50;
            color: white;
        }
        #noBtn {
            background-color: #f44336;
            color: white;
            transition: all 0.2s;
        }
        /* Modal styles */
        .modal {
            display: none;
            position: fixed;
            z-index: 1;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            overflow: auto;
            background-color: rgba(0,0,0,0.4);
        }
        .modal-content {
            background-color: #fefefe;
            margin: 15% auto;
            padding: 20px;
            border: 1px solid #888;
            width: 80%;
            max-width: 400px;
            text-align: center;
        }
        .close {
            color: #aaa;
            float: right;
            font-size: 28px;
            font-weight: bold;
            cursor: pointer;
        }
        .close:hover,
        .close:focus {
            color: black;
            text-decoration: none;
        }
        img {
            max-width: 100%;
        }
    </style>
</head>
<body>
    <h1>Man ja Manshiiii chal le na please!</h1>
    <button id="yesBtn">Yes</button>
    <button id="noBtn">No</button>

    <!-- The Modal -->
    <div id="kissModal" class="modal">
        <div class="modal-content">
            <span class="close">&times;</span>
            <h2>Chalo ab ready ho jao 🥰😘💋</h2>
            <img src="https://media.giphy.com/media/3o7TKz9bX9v9Kz9b9K/giphy.gif" alt="Kiss GIF">
        </div>
    </div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const modal = document.getElementById('kissModal');
        const closeBtn = document.getElementsByClassName('close')[0];

        // Function to move the No button to a random position on hover
        noBtn.addEventListener('mouseover', function() {
            const maxX = window.innerWidth - noBtn.offsetWidth;
            const maxY = window.innerHeight - noBtn.offsetHeight;
            const randomX = Math.random() * maxX;
            const randomY = Math.random() * maxY;
            noBtn.style.left = randomX + 'px';
            noBtn.style.top = randomY + 'px';
            noBtn.style.position = 'absolute';
        });

        yesBtn.addEventListener('click', function() {
            modal.style.display = 'block';
            yesBtn.disabled = true;
            noBtn.disabled = true;
        });

        // Close the modal when the close button is clicked
        closeBtn.onclick = function() {
            modal.style.display = 'none';
        };

        // Close the modal when clicking outside of it
        window.onclick = function(event) {
            if (event.target == modal) {
                modal.style.display = 'none';
            }
        };

        // If No is somehow clicked (though it's hard), do nothing or show a message
        noBtn.addEventListener('click', function() {
            alert('Nice try! 😏');
        });
    </script>
</body>
</html>
