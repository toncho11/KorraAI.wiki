KorraAI uses a simplified plug-in model where your work is compiled to a dll called KorraAI.dll. KorraAI.dll contains all the models (the bots you implemented) and selects which one to be used. The code provided on Github allows an existing model such as Joi to be modified or a new one to be created. Please refer to the [Tutorial](Tutorial) on how to build or re-use an existing model.

How to use the code:

* clone/download the provided Visual Studio solution 2017 from Github
* аdd references in VS 2017/2015 to UnityEngine.dll from a already installed Unity 3D
* compile the provided project with VS to produce the KorraAI.dll 
* download the "body" [KorraAIBody.zip](https://1drv.ms/u/s!AsoOXKPKfQ6FgcpyvB30Zeb7aBTzJQ)
* extract all files and locate the KorraAI.dll file
* replace the KorraAI.dll (from the zip file) with the one you just compiled

The new KorraAI.dll will contain the modifications you made.

The body is a binary compiled Unity 3D application that will load the KorraAI.dll you just compiled and used it to control the bot. Start the application using "Companion.exe".

The SHA1 for the KorraAIBody.zip is 8012DE173B4EA00132E4F329D14668F845BE2B23
