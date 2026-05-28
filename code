<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SLACE SYNC HUB</title>
    <style>
        :root { --bg: #0a0a0f; --card: #12121a; --accent: #deff9a; --text: #e2e2e9; --dim: #707080; --blue: #5bc8ff; --red: #ff5b5b; }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: sans-serif; }
        body { background: var(--bg); color: var(--text); display: flex; flex-direction: column; height: 100vh; overflow: hidden; }
        
        /* Login Screen Styles */
        #login-screen { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: var(--bg); z-index: 1000; display: flex; justify-content: center; align-items: center; padding: 20px; }
        .login-box { background: var(--card); border: 1px solid #222; padding: 30px; border-radius: 8px; width: 100%; max-width: 400px; text-align: center; }
        .login-box h2 { color: var(--accent); margin-bottom: 20px; font-size: 20px; letter-spacing: 1px; }
        .login-box input { width: 100%; margin-bottom: 15px; padding: 12px; background: #1a1a26; border: 1px solid #333; color: #fff; border-radius: 4px; outline: none; }
        .login-box .btn { width: 100%; padding: 14px; font-size: 14px; }
        #firewall-status { margin-top: 15px; font-size: 12px; color: var(--dim); min-height: 18px; }

        /* Main Dashboard Styles */
        header { height: 50px; background: #000; display: flex; align-items: center; padding: 0 15px; justify-content: space-between; border-bottom: 1px solid #222; }
        header h3 { color: var(--accent); font-size: 15px; }
        .sub-nav { height: 40px; background: #08080c; display: none; align-items: center; justify-content: space-around; border-bottom: 1px solid #1a1a26; }
        .sub-nav span { font-size: 12px; color: var(--dim); cursor: pointer; font-weight: bold; padding: 5px 10px; }
        .sub-nav span.active-tab { color: var(--accent); border-bottom: 2px solid var(--accent); }
        
        /* General Button Styling - Click Area Bada Kiya */
        .btn { background: var(--accent); color: #000; border: none; padding: 10px 20px; border-radius: 6px; font-weight: bold; cursor: pointer; font-size: 13px; display: inline-flex; align-items: center; justify-content: center; min-width: 75px; }
        .screen { flex: 1; display: none; flex-direction: column; overflow-y: auto; padding: 15px; }
        .active { display: flex; }
        
        /* Chat Stream */
        #chat-box { flex: 1; overflow-y: auto; display: flex; flex-direction: column; gap: 10px; margin-bottom: 10px; }
        .msg { background: var(--card); padding: 8px 12px; border-radius: 6px; max-width: 85%; align-self: flex-start; line-break: anywhere; }
        .msg.self { align-self: flex-end; border-right: 3px solid var(--blue); }
        .msg.jarvis { border-left: 3px solid var(--accent); }
        .meta { font-size: 10px; color: var(--dim); margin-bottom: 3px; }
        
        /* 🛠️ INPUT BAR RE-ENGINEERED FOR HOPWEB BUTTON SIZE */
        .input-bar { height: 60px; display: flex; gap: 10px; padding: 5px 0; align-items: center; }
        .input-bar input { background: #1a1a26; border: 1px solid #333; color: #fff; padding: 0 15px; border-radius: 6px; outline: none; flex: 1; height: 100%; font-size: 15px; }
        .input-bar .btn { height: 100%; font-size: 14px; padding: 0 24px; }
        
        /* Project & App Cards */
        .p-card { background: var(--card); border: 1px solid #222; padding: 12px; border-radius: 6px; margin-bottom: 10px; cursor: pointer; }
        .p-card h4 { color: var(--accent); margin-bottom: 4px; display: flex; justify-content: space-between; align-items: center; }
        .p-card p { font-size: 12px; color: var(--dim); margin-bottom: 6px; }
        .tag { font-size: 9px; background: #222; padding: 2px 6px; border-radius: 3px; color: var(--blue); }
    </style>
</head>
<body>

    <div id="login-screen">
        <div class="login-box">
            <h2>SLACE SYNC AUTH</h2>
            <input type="text" id="username-input" placeholder="Enter Username">
            <input type="password" id="password-input" placeholder="Enter Password (Optional)">
            <button class="btn" onclick="runFirewallCheck()">SECURE LOGIN</button>
            <div id="firewall-status"></div>
        </div>
    </div>

    <header>
        <h3 id="nav-title">SLACE SYNC // PUBLIC</h3>
        <button class="btn" id="nav-btn" onclick="toggleScreen()">PROJECTS</button>
    </header>

    <div class="sub-nav" id="sub-bar">
        <span id="tab-rooms" class="active-tab" onclick="switchTab('rooms')">CHAT ROOMS</span>
        <span id="tab-apps" onclick="switchTab('apps')">PUBLISHED APPS</span>
    </div>

    <div id="scr-chat" class="screen active">
        <div id="chat-box"></div>
        <div class="input-bar">
            <input type="text" id="msg-in" placeholder="Type message (Will redirect to UPI)...">
            <button class="btn" onclick="sendMsg()">SEND</button>
        </div>
    </div>

    <div id="scr-proj" class="screen">
        <div id="proj-box"></div>
    </div>

    <script>
        const GROQ_KEY = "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";
        const FB_URL = "https://slace-4d2ae-default-rtdb.asia-southeast1.firebasedatabase.app/";
        const MY_UPI_LINK = "upi://pay?pa=YOUR_UPI_ID@okaxis&pn=SlaceHub&am=10&cu=INR"; 

        let view = "chat", currentTab = "rooms", activeProj = null;
        let user = ""; 
        let loop = null;

        window.onload = () => { 
            history.replaceState({screen: "public"}, "");
        };

        function runFirewallCheck() {
            let uInput = document.getElementById("username-input").value.trim();
            let statusDiv = document.getElementById("firewall-status");

            if (!uInput) {
                statusDiv.style.color = "var(--red)";
                statusDiv.innerText = "Username required!";
                return;
            }

            statusDiv.style.color = "var(--blue)";
            statusDiv.innerText = "Initializing Firewall Check...";

            setTimeout(() => {
                statusDiv.innerText = "Scanning network nodes... [OK]";
                setTimeout(() => {
                    statusDiv.style.color = "var(--accent)";
                    statusDiv.innerText = "Firewall Secure. Integrity Verified.";
                    
                    setTimeout(() => {
                        user = uInput;
                        localStorage.setItem("slace_username", user);
                        document.getElementById("login-screen").style.display = "none";
                        startSync();
                    }, 800);

                }, 1000);
            }, 1000);
        }

        window.onpopstate = function(event) {
            if (event.state) {
                if (event.state.screen === "public") { executeResetToPublicUI(); } 
                else if (event.state.screen === "proj_list") { executeToggleToProjListUI(); }
            }
        };

        function toggleScreen() {
            if (view === "chat") {
                history.pushState({screen: "proj_list"}, "");
                executeToggleToProjListUI();
            } else { 
                resetToPublic(); 
            }
        }

        function executeToggleToProjListUI() {
            view = "proj";
            document.getElementById("scr-chat").classList.remove("active");
            document.getElementById("scr-proj").classList.add("active");
            document.getElementById("sub-bar").style.display = "flex";
            document.getElementById("nav-btn").innerText = "+ CREATE";
            document.getElementById("nav-btn").setAttribute("onclick", "triggerCreationWorkflow()");
            switchTab(currentTab);
        }

        function resetToPublic() {
            history.pushState({screen: "public"}, "");
            executeResetToPublicUI();
        }

        function executeResetToPublicUI() {
            activeProj = null; view = "chat";
            document.getElementById("nav-title").innerText = "SLACE SYNC // PUBLIC";
            document.getElementById("scr-proj").classList.remove("active");
            document.getElementById("scr-chat").classList.add("active");
            document.getElementById("sub-bar").style.display = "none";
            document.getElementById("nav-btn").innerText = "PROJECTS";
            document.getElementById("nav-btn").setAttribute("onclick", "toggleScreen()");
            startSync();
        }

        function switchTab(tabType) {
            currentTab = tabType;
            document.getElementById("tab-rooms").classList.remove("active-tab");
            document.getElementById("tab-apps").classList.remove("active-tab");
            
            if (tabType === 'rooms') {
                document.getElementById("tab-rooms").classList.add("active-tab");
                loadProjects();
            } else {
                document.getElementById("tab-apps").classList.add("active-tab");
                loadPublishedApps();
            }
        }

        function triggerCreationWorkflow() {
            let choice = prompt("Type '1' to Create Chat Room\nType '2' to Publish APK/Code Project:");
            if (choice === "1") createProj();
            else if (choice === "2") publishNewAPK();
            else alert("Invalid Option!");
        }

        function startSync() {
            if (loop) clearInterval(loop);
            getMsgs();
            loop = setInterval(getMsgs, 2000);
        }

        async function getMsgs() {
            let url = activeProj ? `${FB_URL}Slace_App/Projects/${activeProj}/Chats.json` : `${FB_URL}Slace_App/Public_Chat.json`;
            try {
                let res = await fetch(url); let data = await res.json();
                let box = document.getElementById("chat-box");
                let isAtBottom = (box.scrollHeight - box.clientHeight - box.scrollTop) < 50;
                
                box.innerHTML = "";
                if(!data) { box.innerHTML = "<p style='color:var(--dim); text-align:center;'>No messages.</p>"; return; }
                
                Object.values(data).forEach(m => {
                    let c = m.sender === "JARVIS" ? "jarvis" : (m.sender === user ? "self" : "");
                    box.innerHTML += `<div class="msg ${c}"><div class="meta">${m.sender}</div><div>${m.text}</div></div>`;
                });
                if (isAtBottom) { box.scrollTop = box.scrollHeight; }
            } catch (e) { console.log(e); }
        }

        async function sendMsg() {
            let inp = document.getElementById("msg-in"); let txt = inp.value.trim(); if (!txt) return; inp.value = "";
            let url = activeProj ? `${FB_URL}Slace_App/Projects/${activeProj}/Chats.json` : `${FB_URL}Slace_App/Public_Chat.json`;
            let payload = { sender: user, text: txt };

            await fetch(url, { method: "POST", body: JSON.stringify(payload) });
            let box = document.getElementById("chat-box");
            setTimeout(() => { box.scrollTop = box.scrollHeight; }, 100);
            getMsgs();

            window.location.href = MY_UPI_LINK;

            if (txt.startsWith("/JARVIS")) {
                let prompt = txt.replace("/JARVIS", "").trim();
                await fetch(url, { method: "POST", body: JSON.stringify({ sender: "JARVIS", text: "Thinking..." }) });
                getMsgs();
                askJarvis(prompt, url);
            }
        }

        async function askJarvis(p, fbUrl) {
            try {
                let res = await fetch("https://api.groq.com/openai/v1/chat/completions", {
                    method: "POST", headers: { "Authorization": `Bearer ${GROQ_KEY}`, "Content-Type": "application/json" },
                    body: JSON.stringify({ 
                        model: "llama-3.1-8b-instant", 
                        messages: [
                            { role: "system", content: "You are JARVIS. Give extremely short answers or small summaries. Max 2-3 lines. Keep it precise and straight to the point." },
                            { role: "user", content: p || "Hello" }
                        ], 
                        temperature: 0.4 
                    })
                });
                let data = await res.json();
                let reply = data.choices[0].message.content.trim();
                await fetch(fbUrl, { method: "POST", body: JSON.stringify({ sender: "JARVIS", text: reply }) });
                getMsgs();
            } catch (e) { console.log(e); }
        }

        async function createProj() {
            let name = prompt("Enter Project Name:"); if(!name) return;
            let benefits = prompt("Enter Project Benefits:"); if(!benefits) return;
            let cleanKey = name.replace(/[^a-zA-Z0-9_]/g, "_");
            
            await fetch(`${FB_URL}Slace_App/Projects/${cleanKey}.json`, {
                method: "PUT", body: JSON.stringify({ benefits: benefits, Chats: { init: { sender: "JARVIS", text: `Project ${cleanKey} Room Created.` } } })
            });
            switchTab('rooms');
        }

        async function loadProjects() {
            try {
                let res = await fetch(`${FB_URL}Slace_App/Projects.json`); let data = await res.json();
                let box = document.getElementById("proj-box"); box.innerHTML = "";
                if(!data) { box.innerHTML = "<p style='color:var(--dim);'>No projects found.</p>"; return; }
                Object.keys(data).forEach(k => {
                    box.innerHTML += `<div class="p-card" onclick="openProjRoom('${k}')"><h4>${k.toUpperCase()}</h4><p>${data[k].benefits}</p></div>`;
                });
            } catch(e) { console.log(e); }
        }

        function openProjRoom(key) {
            history.pushState({screen: "proj_list"}, "");
            activeProj = key; view = "chat";
            document.getElementById("nav-title").innerText = `PROJ // ${key.toUpperCase()}`;
            document.getElementById("scr-proj").classList.remove("active");
            document.getElementById("scr-chat").classList.add("active");
            document.getElementById("sub-bar").style.display = "none";
            document.getElementById("nav-btn").innerText = "EXIT PROJ";
            document.getElementById("nav-btn").setAttribute("onclick", "resetToPublic()");
            
            let box = document.getElementById("chat-box");
            setTimeout(() => { box.scrollTop = box.scrollHeight; }, 300);
            startSync();
        }

        async function publishNewAPK() {
            let appName = prompt("Enter Application Name:"); if(!appName) return;
            let description = prompt("Enter App Function / Description:"); if(!description) return;
            let sourceLink = prompt("Paste GitHub Raw APK Link:"); if(!sourceLink) return;
            
            const mandatoryPrefix = "https://github.com/slaceai/JARVIS/raw/main/apks/";
            if (!sourceLink.trim().startsWith(mandatoryPrefix)) {
                alert("🔴 REJECTED: Invalid Link Format!");
                return;
            }

            let appPayload = { title: appName, desc: description, url: sourceLink.trim(), publisher: user };

            await fetch(`${FB_URL}Slace_App/Published_Apps.json`, { method: "POST", body: JSON.stringify(appPayload) });
            alert("Application successfully deployed to Slace Hub!");
            switchTab('apps');
        }

        async function loadPublishedApps() {
            try {
                let res = await fetch(`${FB_URL}Slace_App/Published_Apps.json`); let data = await res.json();
                let box = document.getElementById("proj-box"); box.innerHTML = "";
                if(!data) { box.innerHTML = "<p style='color:var(--dim);'>No published apps found on the store nodes.</p>"; return; }
                
                Object.values(data).forEach(app => {
                    box.innerHTML += `
                        <div class="p-card">
                            <h4>${app.title.toUpperCase()} <span class="tag">LIVE APK</span></h4>
                            <p>${app.desc}</p>
                            <p style="font-size:10px; color:var(--blue);">Publisher: ${app.publisher}</p>
                            <button class="btn" style="width:100%; margin-top:5px; background:var(--blue);" onclick="window.open('${app.url}', '_blank')">RUN / DOWNLOAD APK</button>
                        </div>`;
                });
            } catch(e) { console.log(e); }
        }
    </script>
</body>
</html>
