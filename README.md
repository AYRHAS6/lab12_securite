# Lab 12 — Bypass de détection Root avec Medusa sur RootBeer Sample

## Environnement

| Composant | Détail |
|-----------|--------|
| OS analyste | Windows 11 |
| Frida Client | frida-tools 14.8.1 / frida 17.9.1 |
| Medusa | Version dev — 124 modules disponibles |
| Émulateur | Genymotion — Phone (Android x86, SDK 28) |
| Frida Server | frida-server sur `/data/local/tmp/frida-server` |
| Application cible | RootBeer Sample — `com.scottyab.rootbeer.sample` |

---

## Qu'est-ce que Medusa ?

Medusa est un framework d'instrumentation dynamique modulaire basé sur Frida. Il automatise les techniques d'analyse dynamique d'applications Android en proposant plus de 90 modules prêts à l'emploi, couvrant des tâches comme le bypass de détection root, le contournement du SSL pinning, l'interception réseau, ou l'analyse de malware. Contrairement à Frida utilisé seul, Medusa permet d'activer des modules de hooking sans avoir à écrire manuellement des scripts JavaScript.

---

## Étape 1 — Installation de Medusa via GitHub

Medusa s'installe en clonant le dépôt officiel puis en installant les dépendances Python :

```powershell
git clone https://github.com/Ch0pin/medusa
cd medusa
pip install -r requirements.txt
```

En cas d'erreur `ModuleNotFoundError: No module named 'readline'` sur Windows :

```powershell
pip install pyreadline3
```

---

## Étape 2 — Lancer frida-server sur Genymotion

Frida-tools est déjà installé sur Windows (version 17.9.1). Avant de lancer Medusa, frida-server doit tourner sur l'émulateur Genymotion :



<img width="1126" height="45" alt="2" src="https://github.com/user-attachments/assets/a1d5c59c-b39b-4dff-8199-2061a28af0b5" />


---

## Étape 3 — Lancer Medusa et sélectionner l'émulateur

Ajouter adb au PATH puis lancer Medusa :

```powershell
$env:PATH += ";C:\Program Files\Genymobile\Genymotion\tools"
cd C:\Users\PC\medusa
python medusa.py
```

Medusa charge ses 124 modules et liste les appareils disponibles :

```
[INFO] - Loading modules...
[INFO] - Total modules available 124
[INFO] - All one....

Available devices:
0) Device(id="local", name="Local System", type='local')
1) Device(id="socket", name="Local Socket", type='remote')
2) Device(id="barebone", name="GDB Remote Stub", type='remote')
3) Device(id="192.168.56.103:5555", name="Phone", type='usb')

Enter the index of the device to use: 3
```

En choisissant l'index **3**, Medusa se connecte à l'émulateur Genymotion et affiche ses propriétés système (fabricant, version Android, SDK, etc.) ainsi que les applications tierces installées, dont `com.scottyab.rootbeer.sample`.

<img width="844" height="913" alt="1" src="https://github.com/user-attachments/assets/a254e838-447f-422e-8eff-a5dc92d40ef5" />

---

## Étape 4 — Sélectionner le module de bypass RootBeer

Dans le prompt Medusa, chercher les modules disponibles liés à la détection root :

```
(192.168.56.103:5555) medusa➤ search root
root_detection/universal_root_detection_bypass
root_detection/rootbeer_detection_bypass
root_detection/rootbeer_detection_bypass_no_obfuscation
root_detection/jailMonkey_react_native
```



<img width="1075" height="303" alt="3" src="https://github.com/user-attachments/assets/2447b8d7-99ab-426d-ade4-e76c6475a0bc" />

---

## Étape 5 — Spawner l'application avec le module actif

```
(192.168.56.103:5555) medusa➤ run -f com.scottyab.rootbeer.sample
Module list has been modified, do you want to recompile? (Y/n) y
Script is compiled
```

Medusa spawne l'application et charge le script anti root detection. La console affiche en temps réel chaque méthode hookée :



<img width="1065" height="561" alt="4" src="https://github.com/user-attachments/assets/590c5ad4-cd2b-4579-98a2-1b34b4d06574" />



## Étape 6 — Confirmation des hooks actifs

Une fois l'application démarrée, Medusa affiche les informations de l'application puis confirme que chaque méthode est bien hookée :



<img width="993" height="582" alt="5" src="https://github.com/user-attachments/assets/d48c0bc3-f073-4232-9edf-14e5a8cf80ba" />

---

## Résultat — Bypass réussi

Sur l'émulateur Genymotion, RootBeer Sample affiche **NOT ROOTED** avec tous les checks en vert :

<img width="457" height="925" alt="last" src="https://github.com/user-attachments/assets/42b4e29b-dedc-4abe-842b-27664aee4747" />

---

## Conclusion

Ce lab démontre la puissance de Medusa comme surcouche à Frida. En quelques commandes — sélection du device, activation du module `rootbeer_detection_bypass_no_obfuscation`, spawn de l'app — l'intégralité des méthodes de détection root de RootBeer est neutralisée automatiquement, sans écrire une seule ligne de JavaScript. Cela illustre l'efficacité des frameworks modulaires pour automatiser les tâches d'analyse dynamique répétitives lors d'un pentest mobile.
