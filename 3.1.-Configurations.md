Configurations

Nel file .ciffisettings è possibile modificare le impostazioni generali del progetto, come le cartelle contenenti assets statici, modificare il nome del file css generato, modificare l’ambiente di default per il comando di build e altre impostazioni:

•	autoprefixer: 'last 12 versions'
•	assetsPath: '../static'
•	assetsPathName: 'src'
•	bundle: 'webpack'
•	defaultBuildEnv: 'local'
•	defaultDevEnv: 'dev'
•	devStartUrl: 'http://test.local/'
•	features: []
•	projectName: 'test'
•	publicPath: './static/'
•	scriptsOutputName: 'main.js'
•	srcPathName: 'src'
•	staticFolders: ['fonts','images']
•	stylesOutputName: 'main.css'

Il file .ciffisettings viene generato durante il setup del progetto e se non modificato correttamente potrebbe causare dei crash e per quasi tutti i miei progetti ho modificato solo staticFolders, aggiungendo i nomi delle cartelle solo da copiare nella cartella di destinazione ['fonts','images',’videos’,’pdf’].
