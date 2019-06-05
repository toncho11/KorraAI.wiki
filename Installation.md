KorraAI uses a simplified plug-in model where your work is compiled to a dll called KorraAI.dll. 

* clone/download the provided Visual Studio solution 2017 (or higher)
* аdd references in VS 2017/2015 to UnityEngine.dll from a already installed Unity 3D
* compile the provided project with VS to produce KorraAI.dll 
* download the "body" [KorraAIBody.zip](https://1drv.ms/u/s!AsoOXKPKfQ6FgcpyvB30Zeb7aBTzJQ)
* extract it and locate the KorraAI.dll
* replace the KorraAI.dll (from the zip file) with the one you just compiled

The body is a binary compiled Unity 3D application that will load the KorraAI.dll you just compiled and used it to control the bot. Start the application using "Companion.exe".

The SHA1 for the KorraAIBody.zip is 8012DE173B4EA00132E4F329D14668F845BE2B23
