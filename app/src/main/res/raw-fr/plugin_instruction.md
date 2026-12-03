Python Runtime permet à AutoJs6 d'exécuter des scripts Python: quand vous exécutez un fichier `.py` dans AutoJs6, ce plugin l'exécute avec CPython 3.13.9 dans son propre processus. Les scripts peuvent utiliser la bibliothèque standard de Python et, grâce au package `autojs6`, appeler des fonctions d'AutoJs6 comme les toasts, le presse-papiers, les boîtes de dialogue, les fichiers, les captures d'écran, la recherche de couleurs et d'images, l'OCR, les sélecteurs d'interface, les appuis et les balayages.

### Prise en main

1. Activez ce plugin dans le Centre des plugins d'AutoJs6. Sous Android 17 et versions ultérieures, l'activation demande l'autorisation d'accéder aux appareils à proximité; accordez-la, sinon ce plugin reste désactivé.
2. Créez dans AutoJs6 un fichier qui se termine par `.py` et écrivez-y du code Python; voir l'exemple ci-dessous.
3. Exécutez le fichier comme d'habitude; la sortie de `print` apparaît en direct dans la console d'AutoJs6.

### Fonctionnalités principales

- **CPython standard**: CPython 3.13.9 avec toute la bibliothèque standard; les scripts peuvent accéder au réseau par la bibliothèque standard.
- **Processus séparé**: les scripts s'exécutent dans le processus de ce plugin; les erreurs n'affectent pas AutoJs6.
- **Fonctions d'AutoJs6**: le package `autojs6` fournit les toasts, le presse-papiers, les boîtes de dialogue, la lecture et l'écriture de fichiers, le lancement d'applications, les captures d'écran, la recherche de couleurs et d'images, l'OCR, les sélecteurs d'interface, les appuis, les balayages et plus encore.
- **Saisie interactive**: quand le script s'exécute au premier plan, `input()` et `getpass.getpass()` affichent une zone de saisie.
- **Projets**: un projet Python peut importer ses propres modules et des packages Python purs, sans installation en ligne.

### Utilisation dans les scripts

Importez le package `autojs6` pour appeler les fonctions d'AutoJs6:

```python
import autojs6
from autojs6 import app, clip, dialogs

print("AutoJs6 " + app.snapshot()["versionName"])
name = dialogs.prompt("Your name?", default="AutoJs6")
clip.set("Hello, " + str(name))
autojs6.toast("Copied to the clipboard")
```

Quand une fonction n'est pas disponible pour cette exécution (par exemple si le service d'accessibilité est désactivé), l'appel lève `CapabilityUnavailableError`:

```python
from autojs6 import automator, CapabilityUnavailableError

try:
    automator.back()
except CapabilityUnavailableError as error:
    print("accessibility is not available:", error)
```

- Le package `autojs6` n'est disponible que dans les scripts exécutés par ce plugin; chaque exécution peut appeler les fonctions d'AutoJs6 au plus 1024 fois.
- Les boîtes de dialogue et `input()` ne fonctionnent qu'au premier plan; les lancements en arrière-plan, comme les tâches planifiées, n'affichent aucune interface.
- Une exécution dure au plus 5 minutes par défaut. L'installation en ligne avec pip n'est pas prise en charge et le bon fonctionnement des bibliothèques natives tierces n'est pas garanti; il n'y a ni scripts d'interface (UI), ni débogueur, ni REPL.

### Prérequis

- Android 7.0 ou version ultérieure et AutoJs6 6.8.0 ou version ultérieure.
- Seuls les appareils 64 bits sont pris en charge (arm64-v8a et x86_64).
- AutoJs6 et ce plugin doivent être signés avec la même signature.
- Ce plugin demande l'autorisation réseau pour que les scripts accèdent au réseau par la bibliothèque standard; sous Android 17 et versions ultérieures, il doit aussi être autorisé à accéder aux appareils à proximité (réseau local).

### Questions fréquentes

**L'exécution signale `PYTHON_RUNTIME_PLUGIN_DISABLED` ou `PYTHON_RUNTIME_PROVIDER_UNTRUSTED`**

Le premier code indique que ce plugin est désactivé dans le Centre des plugins (c'est aussi le cas sous Android 17 et versions ultérieures si l'accès aux appareils à proximité n'est pas autorisé): réactivez-le. Le second indique que ce plugin et AutoJs6 n'ont pas la même signature: vérifiez qu'ils proviennent de la même source de publication.

**Un appel lève `CapabilityUnavailableError`**

La fonction n'est pas disponible pour cette exécution. Les appuis et les sélecteurs d'interface, par exemple, demandent le service d'accessibilité d'AutoJs6, et l'OCR demande un moteur OCR disponible. Activez le service ou la fonction, puis relancez.

**Les boîtes de dialogue ou `input()` signalent `INTERACTIVE_NOT_ALLOWED`**

Le script a été lancé en arrière-plan (par exemple par une tâche planifiée), et une exécution en arrière-plan ne peut afficher aucune interface. Exécutez directement dans AutoJs6 les scripts qui demandent une interaction.

**L'exécution signale `PYTHON_RUNTIME_EXECUTION_TIMEOUT`**

L'exécution a dépassé son délai (5 minutes par défaut). Raccourcissez chaque exécution, par exemple en divisant une grosse tâche en plusieurs exécutions.

Toutes les fonctions du package `autojs6` sont décrites dans [Documentation d'AutoJs6 > Python Runtime](https://supermonster003.github.io/AutoJs6-Documentation/#/pythonRuntime); pour plus d'informations, voir la [page du projet](https://github.com/SuperMonster003/AutoJs6-Plugin-Python-Runtime).
