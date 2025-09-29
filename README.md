DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Malikia wa Nguvu</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: Arial; 
            background: linear-gradient(135deg, #8A2BE2, #FF69B4);
            color: white; 
            min-height: 100vh;
            padding: 20px;
        }
        .container { max-width: 400px; margin: 0 auto; }
        .header { text-align: center; padding: 20px 0; }
        .section { 
            background: rgba(255,255,255,0.1); 
            padding: 15px; 
            margin: 10px 0; 
            border-radius: 10px; 
        }
        button { 
            background: white; 
            color: #8A2BE2; 
            padding: 12px; 
            border: none; 
            border-radius: 5px; 
            margin: 5px 0; 
            font-size: 16px;
            width: 100%;
        }
        .nav { 
            display: flex; 
            justify-content: space-between; 
            margin: 20px 0;
            flex-wrap: wrap;
        }
        .nav-btn { 
            background: rgba(255,255,255,0.2); 
            padding: 10px 5px; 
            border-radius: 8px; 
            text-align: center;
            flex: 1;
            margin: 2px;
            font-size: 11px;
        }
        .item { 
            background: rgba(255,255,255,0.15); 
            padding: 12px; 
            margin: 8px 0; 
            border-radius: 8px; 
        }
        .active { background: rgba(255,255,255,0.3); }
        form input, form select {
            width: 100%;
            padding: 12px;
            margin: 8px 0;
            border: none;
            border-radius: 5px;
        }
        .urgent { 
            background: rgba(255,0,0,0.3); 
            border-left: 4px solid red;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- HEADER -->
        <div class="header">
            <h1>👑 MALIKIA WA NGUVU</h1>
            <p>Clouds TV - Kuinua Wanawake Tanzania</p>
        </div>
        
        <!-- NAVIGATION -->
        <div class="nav">
            <div class="nav-btn active" onclick="showSection('home')">🏠 Mwanzo</div>
            <div class="nav-btn" onclick="showSection('biashara')">💼 Biashara</div>
            <div class="nav-btn" onclick="showSection('taaluma')">🎓 Taaluma</div>
            <div class="nav-btn" onclick="showSection('wajiriwa')">💼 Ajira</div>
            <div class="nav-btn" onclick="showSection('michezo')">⚽ Michezo</div>
            <div class="nav-btn" onclick="showSection('fursa')">🎯 Fursa</div>
            <div class="nav-btn" onclick="showSection('mila')">🌍 Mila</div>
            <div class="nav-btn" onclick="showSection('vikundi')">👥 Vikundi</div>
            <div class="nav-btn" onclick="showSection('events')">📅 Matukio</div>
            <div class="nav-btn" onclick="showSection('usajili')">📝 Jiunge</div>
        </div>
        
        <!-- HOME SECTION -->
        <div id="home" class="section">
            <h2>🏠 Karibu Malikia wa Nguvu</h2>
            <p>Jukwaa la wanawake kujenga uchumi, kujielimisha na kuendeleza mila na desturi.</p>
            
            <div class="item">
                <h3>📊 Takwimu Za Sasa</h3>
                <p>• Wanawake 1,000+ wanajiunga kila mwezi</p>
                <p>• Biashara 500+ zimesajiliwa</p>
                <p>• Ajira 200+ zimetolewa</p>
                <p>• Matukio 100+ kila mwaka</p>
            </div>
            
            <button onclick="showSection('usajili')">🚀 Jiunge Sasa</button>
        </div>
        
        <!-- BIASHARA SECTION -->
        <div id="biashara" class="section" style="display:none">
            <h2>💼 Biashara za Wanawake</h2>
            
            <div class="item">
                <h3>🎀 Vipodozi Asili</h3>
                <p>💰 Bei: TZS 5,000 - 50,000</p>
                <p>📍 Dar, Arusha, Mwanza</p>
                <p>📞 Mama Asha: 0712 345 678</p>
                <button onclick="contactSeller('Vipodozi')">📞 Wasiliana</button>
            </div>
            
            <div class="item">
                <h3>👗 Mitindo ya Kitanzania</h3>
                <p>💰 Bei: TZS 20,000 - 100,000</p>
                <p>📍 Mikoa yote</p>
                <p>📞 Bi Zainab: 0756 789 012</p>
                <button onclick="contactSeller('Mitindo')">📞 Wasiliana</button>
            </div>
            
            <div class="item">
                <h3>🍎 Mboga na Matunda</h3>
                <p>💰 Bei: TZS 3,000 - 15,000</p>
                <p>📍 Morogoro, Mbeya, Iringa</p>
                <p>📞 Mama Neema: 0745 678 901</p>
                <button onclick="contactSeller('Mboga')">📞 Wasiliana</button>
            </div>
        </div>
        
        <!-- TAALUMA SECTION -->
        <div id="taaluma" class="section" style="display:none">
            <h2>🎓 Taaluma na Ujuzi</h2>
            
            <div class="item">
                <h3>💻 Teknolojia na Kompyuta</h3>
                <p>⏰ Muda: Wiki 8</p>
                <p>💰 Ada: TZS 150,000</p>
                <p>📍 Clouds Media Center</p>
                <button onclick="registerCourse('Teknolojia')">📝 Jiandikishe</button>
            </div>
            
            <div class="item">
                <h3>🏥 Afya na Uangalizi</h3>
                <p>⏰ Muda: Miezi 6</p>
                <p>💰 Ada: TZS 300,000</p>
                <p>📍 Chuo cha Afya</p>
                <button onclick="registerCourse('Afya')">📝 Jiandikishe</button>
            </div>
            
            <div class="item">
                <h3>🍳 Upikiaji wa Kibiashara</h3>
                <p>⏰ Muda: Wiki 4</p>
                <p>💰 Ada: TZS 80,000</p>
                <p>📍 Clouds TV Studio</p>
                <button onclick="registerCourse('Upikiaji')">📝 Jiandikishe</button>
            </div>
        </div>
        
        <!-- WAJIRIWA SECTION -->
        <div id="wajiriwa" class="section" style="display:none">
            <h2>💼 Fursa za Ajira</h2>
            
            <div class="item urgent">
                <h3>👩‍🏫 Mwalimu wa Chekechea</h3>
                <p>💰 Mshahara: TZS 600,000</p>
                <p>📍 Dar es Salaam</p>
                <p>⏰ Mwisho wa Maombi: 30/12/2024</p>
                <button onclick="applyJob('Mwalimu')">📄 Omba Ajira</button>
            </div>
            
            <div class="item urgent">
                <h3>💄 Mfanyabiashara Vipodozi</h3>
                <p>💰 Mshahara: TZS 450,000 + Tuzo</p>
                <p>📍 Arusha</p>
                <p>⏰ Mwisho wa Maombi: 25/12/2024</p>
                <button onclick="applyJob('Mfanyabiashara')">📄 Omba Ajira</button>
            </div>
            
            <div class="item">
                <h3>👩‍💼 Meneja wa Biashara</h3>
                <p>💰 Mshahara: TZS 800,000</p>
                <p>📍 Mwanza</p>
                <p>⏰ Mwisho wa Maombi: 15/01/2025</p>
                <button onclick="applyJob('Meneja')">📄 Omba Ajira</button>
            </div>
        </div>
        
        <!-- MICHEZO SECTION -->
        <div id="michezo" class="section" style="display:none">
            <h2>⚽ Michezo na Burudani</h2>
            
            <div class="item">
                <h3>🏐 Mpira wa Wavu (Wanawake)</h3>
                <p>📅 Jumamosi na Jumapili</p>
                <p>📍 Uwanja wa Karume, Dar</p>
                <p>👥 Umri: 18-45 years</p>
                <button onclick="joinSport('Mpira wa Wavu')">🤝 Jiunge Timu</button>
            </div>
            
            <div class="item">
                <h3>💃 Dansi za Asili</h3>
                <p>📅 Jumatano alasiri</p>
                <p>📍 Ukumbi wa Clouds TV</p>
                <p>🎵 Muziki wa asili Tanzania</p>
                <button onclick="joinSport('Dansi')">🤝 Jiunge Kikundi</button>
            </div>
            
            <div class="item">
                <h3>🧘 Yoga na Afya Bora</h3>
                <p>📅 Kila siku asubuhi</p>
                <p>📍 Mazingira ya wazi</p>
                <p>💪 Kwa afya ya akili na mwili</p>
                <button onclick="joinSport('Yoga')">🤝 Jiunge Mazoezi</button>
            </div>
        </div>
        
        <!-- FURSA SECTION -->
        <div id="fursa" class="section" style="display:none">
            <h2>🎯 Fursa za Masoko</h2>
            
            <div class="item urgent">
                <h3>🌍 Soko la Kimataifa</h3>
                <p>📅 Tarehe: 15-20 Januari 2025</p>
                <p>📍 Diamond Jubilee Hall</p>
                <p>💰 Bei ya kiwanja: TZS 50,000</p>
                <button onclick="applyOpportunity('Soko Kimataifa')">🎯 Jiandikishe</button>
            </div>
            
            <div class="item">
                <h3>🛒 Soko la Kilimo</h3>
                <p>📅 Kila Jumapili</p>
                <p>📍 Tabata, Dar es Salaam</p>
                <p>🌱 Wauzaji wa mboga na matunda</p>
                <button onclick="applyOpportunity('Soko Kilimo')">🎯 Jiandikishe</button>
            </div>
            
            <div class="item">
                <h3>👗 Maonyesho ya Mitindo</h3>
                <p>📅 Tarehe: 10 Februari 2025</p>
                <p>📍 Mlimani City</p>
                <p>🎨 Wabunifaji wa nguo</p>
                <button onclick="applyOpportunity('Mitindo')">🎯 Jiandikishe</button>
            </div>
        </div>
        
        <!-- MILA SECTION -->
        <div id="mila" class="section" style="display:none">
            <h2>🌍 Mila na Desturi</h2>
            
            <div class="item">
                <h3>👑 Unyago wa Kienyeji</h3>
                <p>📅 Kila mwezi wa nne</p>
                <p>📍 Kijiji cha Bagamoyo</p>
                <p>🎯 Kwa wasichana waliokomaa</p>
                <button onclick="learnCulture('Unyago')">📚 Jifunze Zaidi</button>
            </div>
            
            <div class="item">
                <h3>🍳 Upishi wa Kiasili</h3>
                <p>📅 Kila Jumatatu</p>
                <p>📍 Clouds TV Kitchen</p>
                <p>🍲 Mapishi ya jadi Tanzania</p>
                <button onclick="learnCulture('Upishi')">📚 Jifunze Zaidi</button>
            </div>
            
            <div class="item">
                <h3>🎵 Muziki wa Asili</h3>
                <p>📅 Kila Ijumaa</p>
                <p>📍 Viwanja vya Taifa</p>
                <p>🥁 Ngoma za kienyeji</p>
                <button onclick="learnCulture('Muziki')">📚 Jifunze Zaidi</button>
            </div>
        </div>
        
        <!-- VIKUNDI SECTION -->
        <div id="vikundi" class="section" style="display:none">
            <h2>👥 Vikundi vya Wamama</h2>
            
            <div class="item">
                <h3>👩‍🍳 Wamama Wakulima - Dar</h3>
                <p>👥 Wanachama: 245</p>
                <p>📍 Maeneo: Tabata, Mbezi, Kigamboni</p>
                <p>📞 Mwenyekiti: Mama Asha - 0712 345 678</p>
                <button onclick="joinGroup('Wakulima Dar')">👥 Jiunga na Kikundi</button>
            </div>
            
            <div class="item">
                <h3>💄 Wafanyabiashara - Arusha</h3>
                <p>👥 Wanachama: 189</p>
                <p>📍 Maeneo: Soko Kuu, Njiro, Sakina</p>
                <p>📞 Mwenyekiti: Bi Zainab - 0756 789 012</p>
                <button onclick="joinGroup('Wafanyabiashara Arusha')">👥 Jiunga na Kikundi</button>
            </div>
            
            <div class="item">
                <h3>👗 Wabunifaji - Mwanza</h3>
                <p>👥 Wanachama: 156</p>
                <p>📍 Maeneo: Nyakato, Igoma, Pamba</p>
                <p>📞 Mwenyekiti: Mama Grace - 0745 678 901</p>
                <button onclick="joinGroup('Wabunifaji Mwanza')">👥 Jiunga na Kikundi</button>
            </div>
        </div>
        
        <!-- EVENTS SECTION -->
        <div id="events" class="section" style="display:none">
            <h2>📅 Matukio na Misiba</h2>
            
            <div class="item urgent">
                <h3>⚰️ Misiba - Pole Sana</h3>
                <p>📅 Tarehe: 18 Desemba 2024</p>
                <p>📍 Msiba wa Mama Sarah - Temeke</p>
                <p>💐 Msaada wa harusi na msiba</p>
                <button onclick="attendEvent('Misiba')">🤝 Wasiliana</button>
            </div>
            
            <div class="item">
                <h3>💼 Mkutano wa Wafanyabiashara</h3>
                <p>📅 Tarehe: 15 Desemba 2024</p>
                <p>📍 Clouds Media, Dar es Salaam</p>
                <p>⏰ Saa: 10:00 asubuhi - 4:00 alasiri</p>
                <button onclick="attendEvent('Mkutano')">✅ Jiandikishe</button>
            </div>
            
            <div class="item">
                <h3>🎤 Tamasha la Muziki</h3>
                <p>📅 Tarehe: 20 Desemba 2024</p>
                <p>📍 Uhuru Gardens, Dar</p>
                <p>🎵 Wanamuziki wa Tanzania</p>
                <button onclick="attendEvent('Tamasha')">✅ Jiandikishe</button>
            </div>
        </div>
        
        <!-- USAJILI SECTION -->
        <div id="usajili" class="section" style="display:none">
            <h2>📝 Fomu ya Kujiunga</h2>
            
            <form onsubmit="submitForm(event)">
                <input type="text" placeholder="Jina Kamili" required>
                <input type="tel" placeholder="Namba ya Simu" required>
                <input type="email" placeholder="Barua Pepe (si lazima)">
                
                <select required>
                    <option value="">Chagua Eneo Unakotoka</option>
                    <option>Dar es Salaam</option>
                    <option>Arusha</option>
                    <option>Mwanza</option>
                    <option>Mbeya</option>
                    <option>Morogoro</option>
                    <option>Dodoma</option>
                    <option>Tanga</option>
                    <option>Kigoma</option>
                    <option>Mtwara</option>
                    <option>Shinyanga</option>
                </select>
                
                <select required>
                    <option value="">Chagua Kikundi Unachotaka</option>
                    <option>Wamama Wakulima</option>
                    <option>Wafanyabiashara Vipodozi</option>
                    <option>Wabunifaji Nguo</option>
                    <option>Wauzaji Mboga na Matunda</option>
                    <option>Watoa Huduma</option>
                    <option>Wanataaluma</option>
                    <option>Wanamichezo</option>
                </select>
                
                <button type="submit">✓ Wasilisha Maombi</button>
            </form>
            
            <div class="item">
                <h3>📞 Mawasiliano ya Haraka</h3>
                <p>📱 Simu: 0655 123 456</p>
                <p>📧 Email: malikia@cloudstv.co.tz</p>
                <p>📍 Ofisi: Clouds Media, Dar es Salaam</p>
                <button onclick="makeCall()">📞 Piga Simu Sasa</button>
            </div>
        </div>
    </div>

    <script>
        // Show/hide sections
        function showSection(sectionName) {
            // Hide all sections
            const sections = ['home', 'biashara', 'taaluma', 'wajiriwa', 'michezo', 'fursa', 'mila', 'vikundi', 'events', 'usajili'];
            sections.forEach(section => {
                document.getElementById(section).style.display = 'none';
            });
            
            // Show selected section
            document.getElementById(sectionName).style.display = 'block';
            
            // Update active nav button
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            event.target.classList.add('active');
        }
        
        // Contact functions
        function contactSeller(product) {
            alert(`Asante! Tutakuunganisha na mwuza ${product}.\n\nSimu: 0655 123 456`);
        }
        
        function registerCourse(course) {
            alert(`Umefanikiwa kujiandikisha kwenye mafunzo ya ${course}!\n\nTutakutumia email ya uthibitisho.`);
        }
        
        function applyJob(job) {
            alert(`Umefanikiwa kuomba ajira ya ${job}!\n\nTutawasiliana nawe kwa maelezo zaidi.`);
        }
        
        function joinSport(sport) {
            alert(`Umefanikiwa kujiunga na ${sport}!\n\nUtapokea ratiba ya mazoezi kwenye simu.`);
        }
        
        function applyOpportunity(opportunity) {
            alert(`Umefanikiwa kujiandikisha kwenye ${opportunity}!\n\nTutakupea maelezo zaidi.`);
        }
        
        function learnCulture(culture) {
            alert(`Umefanikiwa kujiandikisha kujifunza ${culture}!\n\nTutakuwasiliana na ratiba.`);
        }
        
        function joinGroup(group) {
            alert(`Umefanikiwa kujiunga na kikundi cha ${group}!\n\nMwenyekiti atakuwasiliana nawe.`);
        }
        
        function attendEvent(event) {
            alert(`Umefanikiwa kujiandikisha kwenye ${event}!\n\nTutakutumia maelezo ya mahali na muda.`);
        }
        
        function makeCall() {
            alert("Inapiga simu: 0655 123 456\n\nWasiliana na Clouds TV!");
        }
        
        function submitForm(event) {
            event.preventDefault();
            alert("✅ Maombi yamewasilishwa kikamilifu!\n\nTutawasiliana nawe ndani ya saa 48 kwa maelezo zaidi.");
            showSection('home');
        }
    </script>
</body>
</html>
