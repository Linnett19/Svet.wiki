
To add Svet to your development workspace, add the following to your build.gradle:

```repositories{   
     maven {     
          name = "CurseForge"
          url = "https://minecraft.curseforge.com/api/maven/" 
     }
}
```

above
```
apply plugin: 'net.minecraftforge.gradle'
```
Below, add
```
compile 'svet:svet:VERSION_NUMBER-MC_VERSION:deobf'
```



(where VERSION_NUMBER is a version of Svet, ex. 1.0.0, and MC_VERSION would be the minecraft version, ex. 1.20.1) inside the dependencies block. Your build.gradle should look similar to the following

```
buildscript {


}

repositories{

	maven {

            name = "CurseForge"
            url = "https://minecraft.curseforge.com/api/maven/"

    }

}

apply plugin: 'net.minecraftforge.gradle'



dependencies {

    minecraft 'net.minecraftforge:forge:MC_VERSION-FORGE_VERSION'

    compile 'svet:svet:1.0.0-1.20.1:deobf'

}
```