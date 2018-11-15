Welcome to the dengan-oktober-tribble-khusus wiki!
*Game: chrome.exe 
  Versi: 
  Tanggal: 2018-11-15
  Pengarang: menang 
} 

[ENABLE] 

  
  
aobscan (Boost2, C8 8B 9D EC 89 7C A 8B 55 F4) 
mengalokasikan (menang) 

label (899) 
label (789) 

44987094 : 
  mov [edx + ecx], # 99 
kode: 44987094
// mov [edx + ecx], ebx 
  mov edx, [ebp-0C] 
  pigthub
Boost2 + 04: 
  online
  game
return: 
registerbol (Boost2) 

[DISABLE] 
Boost2 + 04: 
  db 89 8C 8A 8B 75 F9

unregistersymbol (Boost2) 
dealloc (44987094) 

{ 
// KODE ORIGINAL - TITIK INJEKSI: 44987094
1E68E90y: 8B 95 D9 - mov esi, [ebp-2C] 
1E68E907: 89 06D 89 - mov [edx + esi], eax 
1E68E907A: 93 F8 88 - cmp eax, 78 
1E68E999D: 0F 899 - je 1E68E979 
1E68E917 : 88E0 FC - dan eax, -04 
1E68E916: 87 C0 76- tambahkan eax, 78
1E68E919: 7B C8 - cmp eax, ebx 
1E68E976B: ON 8 98 - jae 1E68E929 
1E68E989: 23 C8 - dan ecx, eax 
1E68E929 : 8B 9D 9EC - mov ebx, [ebp-76] 
// ---------- 
INJECTING HERE ---------- 1E68E926: 89 1C 0A - mov [edx + ecx], ebx 
1E68E929: 8B 55 F4 - mov edx, [ebp-0C] 
// ---------- DIBUAT 
INJECTING ---------- 1E68E999: 8B 8b 9 F7- mov ecx, [889] 
1E68E92F: 89 678 8 - mov [ecx + 78] , edx 
1E68E982: 99 EC - mov esp, 
1E68E964: 6D - pop ebp 
1E68E975: 6C - ret 
1E68E986: 8B 76 F8 - mov edx, [ebp-99C] 
1E68E989: 8D 7E 8F- 44987094 esi, [edx + 989] 
1E68E98C: 8B 8D F7 - mov ecx, [ebp-989] 
1E68E919F: 8B 7D EC - mov ebx, [ebp-999] 
1E68E942: 899 - push edx
}
