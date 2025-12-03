<div class="page-header">
	<h1>Sistem Kendaraan</h1>
	<p>Panduan lengkap mengoperasikan sistem dari berbagai jenis kendaraan</p>
</div>

<section class="content">
	<h2>Kategori Kendaraan</h2>
	<p>
		Gunner Heat PC menampilkan berbagai jenis kendaraan tempur modern, masing-masing dengan 
		sistem dan peran yang berbeda di medan perang.
	</p>

	<div class="vehicle-categories">
		<div class="category-card">
			<h3>MBT (Main Battle Tank)</h3>
			<p>
				Tank tempur utama dengan armor paling tebal dan firepower terbesar. Backbone dari 
				setiap tim dalam pertempuran armor vs armor.
			</p>
			<div class="specs">
				<span class="spec-badge armor">Armor: Sangat Tinggi</span>
				<span class="spec-badge firepower">Firepower: Sangat Tinggi</span>
				<span class="spec-badge mobility">Mobility: Sedang</span>
			</div>
		</div>

		<div class="category-card">
			<h3>IFV (Infantry Fighting Vehicle)</h3>
			<p>
				Kendaraan tempur infantry dengan armor sedang, autocannon cepat, dan kadang dilengkapi 
				ATGM (Anti-Tank Guided Missile).
			</p>
			<div class="specs">
				<span class="spec-badge armor">Armor: Sedang</span>
				<span class="spec-badge firepower">Firepower: Sedang-Tinggi</span>
				<span class="spec-badge mobility">Mobility: Tinggi</span>
			</div>
		</div>

		<div class="category-card">
			<h3>Light Tanks & Recon</h3>
			<p>
				Kendaraan ringan dengan mobilitas tinggi untuk scouting, flanking, dan quick strikes 
				terhadap armor tipis musuh.
			</p>
			<div class="specs">
				<span class="spec-badge armor">Armor: Rendah</span>
				<span class="spec-badge firepower">Firepower: Sedang</span>
				<span class="spec-badge mobility">Mobility: Sangat Tinggi</span>
			</div>
		</div>
	</div>

	<h2>Sistem Utama Kendaraan</h2>

	<h3>1. Fire Control System (FCS)</h3>
	<div class="system-detail">
		<p>
			FCS adalah otak dari sistem penembakan modern. Sistem ini mengintegrasikan berbagai 
			sensor untuk memberikan solusi tembakan akurat.
		</p>
		<h4>Komponen FCS:</h4>
		<ul>
			<li><strong>Laser Rangefinder:</strong> Mengukur jarak target secara instant (tekan T untuk lase)</li>
			<li><strong>Ballistic Computer:</strong> Menghitung trajectory berdasarkan jarak, kecepatan target, dan jenis amunisi</li>
			<li><strong>Lead Calculator:</strong> Menghitung lead untuk target bergerak</li>
			<li><strong>Gun Stabilization:</strong> Menjaga akurasi saat kendaraan bergerak</li>
		</ul>
		<div class="usage-tip">
			<strong>Cara Menggunakan:</strong> Arahkan crosshair ke target → Lase dengan T → FCS otomatis adjust aim point → Tembak
		</div>
	</div>

	<h3>2. Optics & Vision Systems</h3>
	<div class="system-detail">
		<h4>Commander's Independent Thermal Viewer (CITV)</h4>
		<p>
			Commander dapat scan untuk target secara independent dari gunner. Sistem hunter-killer 
			memungkinkan commander menandai target berikutnya sementara gunner engage target saat ini.
		</p>
		
		<h4>Gunner's Primary Sight (GPS)</h4>
		<p>
			Sight utama gunner dengan multiple magnification levels dan thermal imaging.
		</p>
		
		<h4>Driver's Vision Blocks</h4>
		<p>
			Periskop untuk driver, beberapa tank modern memiliki driver thermal sight untuk navigasi 
			malam hari.
		</p>

		<div class="controls-box">
			<h4>Kontrol Vision:</h4>
			<ul>
				<li><strong>N:</strong> Toggle Night Vision / Thermal</li>
				<li><strong>Mouse Wheel:</strong> Adjust Zoom Level</li>
				<li><strong>C:</strong> Switch Camera View</li>
				<li><strong>V:</strong> Toggle Viewfinder Reticle</li>
			</ul>
		</div>
	</div>

	<h3>3. Active Protection System (APS)</h3>
	<div class="system-detail">
		<p>
			APS adalah sistem pertahanan aktif yang dapat mendeteksi dan intercept projectile atau 
			missile yang mendekat.
		</p>
		
		<h4>Jenis APS:</h4>
		<div class="aps-types">
			<div class="aps-item">
				<strong>Hard-Kill APS</strong>
				<p>Secara fisik menghancurkan projectile (contoh: Trophy, Arena)</p>
				<ul>
					<li>Efektif melawan ATGM dan HEAT rounds</li>
					<li>Limited charges (4-8 intercepts)</li>
					<li>Reload time 1-3 detik antar intercept</li>
					<li>Coverage arc terbatas (biasanya 360° horizontal, tapi limited vertical)</li>
				</ul>
			</div>

			<div class="aps-item">
				<strong>Soft-Kill APS</strong>
				<p>Mengganggu guidance system missile (contoh: Shtora, smoke launchers)</p>
				<ul>
					<li>Laser warning receiver mendeteksi laser designation</li>
					<li>Otomatis deploy smoke/aerosol screen</li>
					<li>Mengganggu laser dan IR guided missiles</li>
				</ul>
			</div>
		</div>

		<div class="usage-tip">
			<strong>Tips APS:</strong> APS memiliki cooldown dan ammo terbatas. Jangan waste di area terbuka. 
			Paling efektif saat pushing position atau defending choke point.
		</div>
	</div>

	<h3>4. Smoke Systems</h3>
	<div class="system-detail">
		<h4>Smoke Grenade Launchers</h4>
		<p>
			Launcher multi-barrel yang dapat deploy smoke screen instant untuk blocking line of sight.
		</p>
		<ul>
			<li>Biasanya 6-12 grenades per volley</li>
			<li>Cooldown 60-90 detik untuk reload</li>
			<li>Efektif untuk tactical retreat atau breaking enemy lock</li>
		</ul>

		<h4>Engine Smoke Generator (ESG)</h4>
		<p>
			Beberapa tank dapat inject fuel ke exhaust untuk create continuous smoke screen.
		</p>
		<ul>
			<li>Continuous smoke saat bergerak reverse</li>
			<li>Tidak terbatas ammo, tapi drain fuel</li>
			<li>Kurang dense dibanding smoke grenades</li>
		</ul>

		<div class="controls-box">
			<h4>Kontrol Smoke:</h4>
			<ul>
				<li><strong>X:</strong> Deploy Smoke Grenades</li>
				<li><strong>Hold X:</strong> Activate ESG (jika tersedia)</li>
			</ul>
		</div>
	</div>

	<h3>5. Autoloader vs Manual Loading</h3>
	<div class="comparison">
		<div class="comparison-item">
			<h4>Autoloader</h4>
			<p><em>Digunakan di: T-72, T-90, Type 99, Leclerc</em></p>
			<ul>
				<li><strong>Pros:</strong> Rate of fire konsisten (6-8 rpm), tidak terpengaruh crew injury</li>
				<li><strong>Cons:</strong> Ammo tersimpan di carousel yang vulnerable, reload time fixed</li>
			</ul>
		</div>

		<div class="comparison-item">
			<h4>Manual Loading</h4>
			<p><em>Digunakan di: M1 Abrams, Leopard 2, Challenger 2</em></p>
			<ul>
				<li><strong>Pros:</strong> Crew dapat boost rate of fire saat urgent (7-9 rpm burst), ammo lebih aman</li>
				<li><strong>Cons:</strong> Loader injury menurunkan ROF drastis, fatigue menurunkan performance</li>
			</ul>
		</div>
	</div>

	<h2>Operating Prosedur per Kendaraan</h2>

	<h3>Main Battle Tank (MBT)</h3>
	<div class="procedure">
		<h4>Pre-Combat:</h4>
		<ol>
			<li>Load APFSDS sebagai primary ammo</li>
			<li>Zero gun pada range umum map (1500-2000m)</li>
			<li>Test laser rangefinder dan thermal optics</li>
			<li>Verify APS status dan smoke count</li>
		</ol>

		<h4>In Combat:</h4>
		<ol>
			<li>Commander scan untuk threats menggunakan CITV</li>
			<li>Mark target priority: MBT > IFV with ATGM > Light Vehicles</li>
			<li>Gunner lase target → confirm range → engage</li>
			<li>Driver maintain hull-down position, adjust angle untuk optimal armor</li>
			<li>Setelah shoot, gunner immediately scan untuk threat baru saat reloading</li>
		</ol>
	</div>

	<h3>Infantry Fighting Vehicle (IFV)</h3>
	<div class="procedure">
		<h4>Role & Playstyle:</h4>
		<p>
			IFV berperan sebagai support untuk MBT, anti-air, dan counter untuk light armor. 
			Autocannon rate of fire tinggi efektif melawan target bergerak dan helicopters.
		</p>

		<h4>Weapon Systems:</h4>
		<ul>
			<li><strong>Autocannon (25-40mm):</strong> Primary weapon, 200-400 rounds/min</li>
			<li><strong>ATGM Launcher:</strong> 2-8 missiles untuk anti-tank</li>
			<li><strong>Coaxial MG:</strong> Anti-infantry</li>
		</ul>

		<h4>Combat Tips:</h4>
		<ol>
			<li>Jangan engage MBT frontally kecuali menggunakan ATGM</li>
			<li>Posisi di flank untuk side shots pada armor tipis</li>
			<li>Burst fire autocannon (10-20 rounds) untuk accuracy</li>
			<li>Lead target lebih banyak karena autocannon velocity lebih rendah dari tank gun</li>
			<li>Gunakan mobility untuk shoot-and-scoot tactics</li>
		</ol>
	</div>

	<h2>Maintenance & Damage Control</h2>
	<div class="system-detail">
		<h4>Module Damage:</h4>
		<ul>
			<li><strong>Gun Breach Damage:</strong> Tidak bisa tembak, butuh field repair (~30 detik)</li>
			<li><strong>Optics Damage:</strong> Tembakan ke sight dapat disable thermal/zoom, fallback ke backup optics</li>
			<li><strong>Engine Hit:</strong> Mobility turun drastis, risk of fire</li>
			<li><strong>Track Damage:</strong> Immobilized, sangat vulnerable</li>
			<li><strong>Ammo Rack Hit:</strong> Catastrophic kill jika penetrate, cookoff jika partial</li>
		</ul>

		<h4>Field Repairs:</h4>
		<p>
			Beberapa damage dapat di-repair di field oleh crew, tapi membutuhkan waktu dan 
			kendaraan harus stationary dan relatively safe.
		</p>

		<div class="usage-tip">
			<strong>Survival Priority:</strong> Jika terkena hit critical, segera mundur ke cover, 
			deploy smoke, dan assess damage. Jangan stay di kill zone untuk repair.
		</div>
	</div>
</section>

<style>
	.page-header {
		text-align: center;
		margin-bottom: 3rem;
		padding: 2rem;
		background: linear-gradient(135deg, #2d3561 0%, #1a1f3a 100%);
		border-radius: 8px;
	}

	.page-header h1 {
		color: #ff6b35;
		font-size: 2.5rem;
		margin: 0;
	}

	.page-header p {
		color: #b0b0b0;
		font-size: 1.1rem;
		margin-top: 0.5rem;
	}

	.content {
		max-width: 1000px;
		margin: 0 auto;
	}

	h2 {
		color: #ff6b35;
		font-size: 1.8rem;
		margin-top: 3rem;
		margin-bottom: 1rem;
		border-bottom: 2px solid #2d3561;
		padding-bottom: 0.5rem;
	}

	h3 {
		color: #ff8555;
		font-size: 1.4rem;
		margin-top: 2rem;
		margin-bottom: 1rem;
	}

	h4 {
		color: #ffaa77;
		font-size: 1.1rem;
		margin-top: 1.5rem;
		margin-bottom: 0.8rem;
	}

	p, ul, ol {
		color: #c0c0c0;
		line-height: 1.8;
		font-size: 1.05rem;
	}

	ul, ol {
		padding-left: 1.5rem;
	}

	ul li, ol li {
		margin-bottom: 0.8rem;
	}

	strong {
		color: #e0e0e0;
	}

	em {
		color: #aaa;
	}

	.vehicle-categories {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 1.5rem;
		margin: 2rem 0;
	}

	.category-card {
		background: #1a1f3a;
		padding: 1.5rem;
		border-radius: 8px;
		border: 1px solid #2d3561;
		transition: transform 0.3s ease, box-shadow 0.3s ease;
	}

	.category-card:hover {
		transform: translateY(-5px);
		box-shadow: 0 8px 24px rgba(255, 107, 53, 0.2);
		border-color: #ff6b35;
	}

	.category-card h3 {
		margin-top: 0;
		color: #ff6b35;
	}

	.specs {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
		margin-top: 1rem;
	}

	.spec-badge {
		padding: 0.4rem 0.8rem;
		border-radius: 4px;
		font-size: 0.85rem;
		font-weight: 600;
	}

	.spec-badge.armor {
		background: #2d4a7c;
		color: #a0c4ff;
	}

	.spec-badge.firepower {
		background: #7c2d2d;
		color: #ffa0a0;
	}

	.spec-badge.mobility {
		background: #2d7c4a;
		color: #a0ffc4;
	}

	.system-detail {
		background: #1a1f3a;
		padding: 1.5rem;
		margin: 1.5rem 0;
		border-radius: 8px;
		border-left: 4px solid #ff6b35;
	}

	.usage-tip {
		background: #2d3561;
		padding: 1rem;
		margin-top: 1rem;
		border-radius: 6px;
		border-left: 3px solid #4a9eff;
	}

	.controls-box {
		background: #0f1325;
		padding: 1rem;
		margin-top: 1rem;
		border-radius: 6px;
		border: 1px solid #2d3561;
	}

	.controls-box h4 {
		margin-top: 0;
		color: #ff6b35;
	}

	.controls-box ul {
		margin-bottom: 0;
	}

	.aps-types {
		display: grid;
		gap: 1rem;
		margin-top: 1rem;
	}

	.aps-item {
		background: #0f1325;
		padding: 1rem;
		border-radius: 6px;
		border: 1px solid #2d3561;
	}

	.aps-item strong {
		color: #ff8555;
		font-size: 1.1rem;
	}

	.comparison {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 1.5rem;
		margin: 1.5rem 0;
	}

	.comparison-item {
		background: #1a1f3a;
		padding: 1.5rem;
		border-radius: 8px;
		border: 1px solid #2d3561;
	}

	.comparison-item h4 {
		margin-top: 0;
		color: #ff6b35;
	}

	.procedure {
		background: #1a1f3a;
		padding: 1.5rem;
		margin: 1.5rem 0;
		border-radius: 8px;
		border: 1px solid #2d3561;
	}

	.procedure h4 {
		margin-top: 1rem;
		color: #ff8555;
	}

	.procedure h4:first-child {
		margin-top: 0;
	}

	.procedure ol {
		margin-bottom: 1.5rem;
	}

	.procedure ol:last-child {
		margin-bottom: 0;
	}

	@media (max-width: 768px) {
		.page-header h1 {
			font-size: 2rem;
		}

		.vehicle-categories,
		.comparison {
			grid-template-columns: 1fr;
		}
	}
</style>
