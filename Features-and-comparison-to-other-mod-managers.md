There's a few mod managers around these days and it's may be a bit difficult to choose the one you need. This page is designed to highlight key features of known mod managers.

# Legend
* KMM - Kortex Mod Manager ([Nexus page](https://www.nexusmods.com/skyrim/mods/90868))
* MO1 - [Mod Organizer 1](https://www.nexusmods.com/skyrim/mods/1334) (version 1.x)
* MO2 - [Mod Organizer 2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) (version 2.x)
* NMM - [Nexus Mod Manager](https://www.nexusmods.com/site/mods/4)
* [Vortex](https://www.nexusmods.com/about/vortex) - a successor to NMM by Nexus Mods.

# Features
<table>
	<tbody>
		<tr align="center">
			<th />
			<th>Kortex</th>
			<th>MO2</th>
			<th>MO1</th>
			<th>Vortex</th>
			<th>NMM</th>
		</tr>
		<tr>
			<td class="feature-name">Supported games</td>
			<td id="KMM">
				TES games starting from Morrowind.
				<br>
				Fallout series starting from <b>Fallout 3</b> and <b>Sacred 2</b>.
			</td>
			<td id="MO2">
				TES games starting from Morrowind.
				<br>
				Fallout series starting from <b>Fallout 3</b>.
			</td>
			<td id="MO1">
				Oblivion, Skyrim, Fallout 3, Fallout: New Vegas.
			</td>
			<td id="Vortex">
				Supports over 50 games including TES and Fallout games.
			</td>
			<td id="NMM">
				Supports many games including TES and Fallout games.
			</td>
		</tr>
		<tr>
			<td class="feature-name">Profile management</td>
			<td id="KMM.MO2" colspan="2">
				Multiple instances per game, multiple profiles per instance.
			</td>
			<td id="MO1">
				One instance for one MO installation, multiple profiles per instance.
			</td>
			<td id="Vortex">-</td>
			<td id="NMM">
				Multiple profiles per game.
			</td>
		</tr>
		<tr>
			<td class="feature-name">Supported mod package formats</td>
			<td id="KMM">FOMod (XML), KMP</td>
			<td id="MO2.MO1" colspan="2">
				FOMod (XML, C#), freeform
			</td>
			<td id="Vortex">FOMod (XML), freeform</td>
			<td id="NMM">FOMod (XML, C#), simple</td>
		</tr>
		<tr>
			<td class="feature-name">Virtualization scheme</td>
			<td id="KMM">
				<b><a href="https://github.com/KerberX/KxVirtualFileSystem">KxVFS</a></b> - based on <b><a href="https://github.com/dokan-dev/dokany">Dokany</a></b> - kernel-mode file system driver.
			</td>
			<td id="MO2">
				<b><a href="https://github.com/ModOrganizer2/usvfs">USVFS</a></b> - user-mode WinAPI hooks, a successor to the <b>hook.dll</b>.
			</td>
			<td id="MO1">
				<b>Hook.dll</b> - a user-mode WinAPI hooks.
			</td>
			<td id="Vortex">
				Hardlinks by default, symlinks as optional and not recommended, usvfs as extension and move on certain specific games.
			</td>
			<td id="NMM">
				Symlinks
			</td>
		</tr>
		<tr>
			<td class="feature-name">Web-integration</td>
			<td id="KMM">NexusMods, partially LoversLab and tesall.ru</td>
			<td id="MO2.MO1.Vortex.NMM" colspan="4">
				NexusMods
			</td>
		</tr>
		<tr align="center">
			<td class="feature-name" align="left">Auto-update check</td>
			<td id="KMM">:x:</td>
			<td id="MO2">:heavy_check_mark:</td>
			<td id="MO1">-</td>
			<td id="Vortex.NMM" colspan="2">:heavy_check_mark:</td>
		</tr>
		<tr align="center">
			<td class="feature-name" align="left">Integrated download manager</td>
			<td id="KMM.MO2.MO1.Vortex.NMM" colspan="5">:heavy_check_mark:</td>
		</tr>
		<tr align="left">
			<td class="feature-name">
				Available translation
				<br>
				<i>default distribution</i>
			</td>
			<td id="KMM">
				<ul>
					<li>English</li>
					<li>Russian</li>
				</ul>
			</td>
			<td id="MO2">
				<ul>
					<li>English</li>
					<li>French</li>
					<li>Dutch</li>
					<li>Polish</li>
					<li>Italian</li>
					<li>Spanish</li>
					<li>Russian</li>
					<li>Portuguese</li>
					<li>Chinese</li>
					<li>Japanese</li>
				</ul>
			</td>
			<td id="MO1">
				<ul>
					<li>English</li>
					<li>...</li>
				</ul>
			</td>
			<td id="Vortex.NMM" colspan="2">
				<ul>
					<li>English</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td class="feature-name">Extensions</td>
			<td id="KMM">Not supported</td>
			<td id="MO2.MO1" colspan="2">
				Bundeled with some extensions, additional are available at NexusMods.
			</td>
			<td id="Vortex">
				Additional extensions are available at NexusMods
			</td>
			<td id="NMM">Not supported</td>
		</tr>
	</tbody>
</table>
