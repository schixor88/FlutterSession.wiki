## Preparation topics
- `git fetch origin firebase` get the firebase branch
- `git checkout firebase` checkout there
- `flutter pub get` get libs
- Firebase
- CLI
- NodeJS / NPM
- Authentication?

## Connect Firebase to Android Studio and Your Project
- Install and Configure Node.js with [node-version-manager](https://github.com/coreybutler/nvm-windows)
- Goto [firebase console](https://console.firebase.google.com/)
- Create a firebase account with your own gmail
- Install Firebase CLI via terminal with : `npm install -g firebase-tools`
- Now to login, in the terminal, run `firebase login`
- Login using the previously used gmail
- Allow any step asked with `y` or `yes`

![image](https://user-images.githubusercontent.com/17951275/210831666-b2bcb5ce-e098-444c-843f-aadac5dea1a1.png)
- Goto Android Studio > Terminal > `dart pub global activate flutterfire_cli`
- Also > Android Studio Terminal > `flutter pub add firebase_core`
-  Also > Android Studio Terminal > `flutter pub add firebase_auth`
- in your project directory run : `flutterfire configure`
- you will be asked to select a project, create a project if you don't have one
- select the platform as `android`
- now you'll receive Firebase ID

![image](https://user-images.githubusercontent.com/17951275/210838328-4ba93000-998e-4b5d-9dcd-ead919056073.png)

## Initialize Firebase
- Now you have `flutterfire` configured
- You have `firebase_core` installed
- You have `firebase_auth` installed

🥇  Lookbacks and Questions

## Code
### main.dart
>  todo 0
```dart
Future<void> main() async{
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform
  );
  runApp(const MyApp());
}
```

- This will initialize the firebase to this project
- Enable Email/Password with a testUser in Firebase Console

### login_screen.dart
> todo 1
- make stateful class
> todo 2 and 3
- make a formKey
- create 2 strings as email and password to store them
- check for previous login state
```dart
class _LoginScreenState extends State<LoginScreen> {
  final _formKey = GlobalKey<FormState>();

  String email = "";
  String password = "";
  bool login = false;

  @override
  void initState() {
    checkIfLoggedIn();
  }

  void checkIfLoggedIn() {
    FirebaseAuth.instance.authStateChanges().listen((User? user) {
      if (user == null) {
        print("No Users");
      } else {
        Navigator.of(context).push(MaterialPageRoute(
          builder: (context) => const LandingScreen(),
        ));
      }
    });
  }

  @override
  Widget build(BuildContext context) {
```

- below Welcome Text, create a Form
> todo 4 and 5
```dart
 Form(
                      key: _formKey,
                      child: Column(
                        children: [
                          TextFormField(
                            decoration: InputDecoration(hintText: "Username"),
                            onSaved: (value) {
                              setState(() {
                                email = value!;
                              });
                            },
                            validator: (value) {
                              if (value!.isEmpty) {
                                return "Email cannot be empty";
                              } else {
                                return null;
                              }
                            },
                          ),
                          Gap(20),
                          TextFormField(
                            decoration: InputDecoration(hintText: "Password"),
                            onSaved: (value) {
                              setState(() {
                                password = value!;
                              });
                            },
                            validator: (value) {
                              if (value!.isEmpty) {
                                return "Password cannot be empty";
                              } else {
                                return null;
                              }
                            },
                          ),
                          Gap(40),
                          SizedBox(
                            width: double.infinity,
                            height: 50,
                            child: ElevatedButton(
                             // todo 6 7
                              onPressed: () async {
                                if (_formKey.currentState!.validate()) {
                                  _formKey.currentState!.save();
                                  try{
                                    await FirebaseAuth.instance
                                        .signInWithEmailAndPassword(
                                        email: email, password: password);
                                    print("Success");
                                    ScaffoldMessenger.of(context).showSnackBar(
                                        SnackBar(
                                            content: Text("Login Success Full"))
                                    );
                                  }on FirebaseAuthException catch(e){
                                    print("Error: "+e.message!);
                                    ScaffoldMessenger.of(context).showSnackBar(
                                        SnackBar(
                                            content: Text(e.message!))
                                    );
                                  }

                                }
                                Navigator.of(context).push(MaterialPageRoute(
                                  builder: (context) => const LandingScreen(),
                                ));
                              },
                              child: Text(
                                "LOGIN",
                                style: TextStyle(fontSize: 18),
                              ),
                            ),
                          ),
                        ],
                      )),
```
### Important
- onSaved
- validator
- onPressed() : async {...}
- await FirebaseAuth.instance.signInWithEmailAndPassword()
- try on catch


🥇  Lookbacks and Questions
- firebase
