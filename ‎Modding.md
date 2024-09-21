# Properties
**Properties** are the main way you'll be modding **Chaos Polarity.**

**Properties** contain values that the mod uses to do what it does. 

_(ex: damage and defense)_

  ### ‎
  ### ‎

  ## How do I modify Properties?
  Go to the **Chaos Polarity** mod folder.

  ![polarity_folder](https://github.com/thej01/SF-Chaos-Polarity/assets/152479044/4ad09074-2a43-433a-bd33-86d997da2438)

  Then to the **properties** folder.

  ![properties_folder](https://github.com/thej01/SF-Chaos-Polarity/assets/152479044/923ecbaa-13c4-4825-82d8-d34b9e5615b5)

  ...And there you go!

  You can now edit _Global Properties_ and _Difficulty Based Properties!_

  _Global Properties_ are shared between all difficulties where as _Difficulty Based Properties_ are dependent on the players difficulty.

  To begin editing, just open up a _.INI_ file. There are comments marked with the _**";"**_ symbol. Those usually tell you about the property.

***

### ‎
### ‎
### ‎

# Localization
**Localization** files are how you edit **Chaos Polarity's** text. 

_(ex: Combo/Combat Rank text)_

  ### ‎
  ### ‎

  ## How do I modify Localization?
  Go to the **Chaos Polarity** mod folder.

  ![polarity_folder](https://github.com/thej01/SF-Chaos-Polarity/assets/152479044/4ad09074-2a43-433a-bd33-86d997da2438)


  Then to the **lang** folder.


  ![lang_folder](https://github.com/thej01/SF-Chaos-Polarity/assets/152479044/f2212b2d-a3c7-4ead-9f3f-33a0f5d0b264)


  ...And there you go!

  To begin editing, just open up a _.INI_ file. There are comments marked with the _**";"**_ symbol. Those usually tell you about the text you're editing.

***

### ‎
### ‎
### ‎

# HMM Codes (Advanced)
_**This guide will assume you already know the basics of making HMM Codes, and have also read the Properties and Localization guides.**_

_HMM Codes_ can modify **Chaos Polarity's** **Properties** and **Localization** without replacing the base files!

  ### ‎
  ### ‎

  ## Step 1: PolarityAPI Library
  You will need the [**PolarityAPI**](https://github.com/thej01/SF-Chaos-Polarity/blob/main/Chaos%20Polarity/PolarityAPI.hmm) library in order to get started.
  Copy & Paste the library into your _HMM Code_ file.

  ### ‎
  ### ‎

  ## Step 2: Making the Code off the template
  Here's an example [**Code**](https://github.com/thej01/SF-Chaos-Polarity/tree/main/wiki/Localization%20Template) that replaces the `ranks.ini` file for the **English Localization**
  ```
    Code "Remixed Ranks" by "thej01"
    //
        #lib "HMM"
        #lib "PolarityAPI"

        // Get Chaos Polarity mod data using the ModID for Chaos Polarity
        static HMM.Mod PolarityMod = HMM.GetModByID("thej01_ChaosPolarity");
    //
    {
        // PolarityMod will be null if Chaos Polarity is not installed/enabled.
        if (PolarityMod != null)
            // Redirect English ranks localization to this mod using the ModID
            PolarityAPI.Paths.EN.ranks.ModName = "thej01_remixed_ranks";
    }
  ```
  When **Chaos Polarity** is disabled, this code will do _nothing_.

  _Otherwise,_ it will replace the **English** `ranks.ini` file with this:
  ```
        [Main]
        ComboRankName="Style Grading: "
        CombatRankName="Style Grading: "
        ; Combat rank is used during titan fights

        [Rank0]
        Name="Exhausting..."
        NameSS="Exhausting..."

        [Rank1]
        Name="Dastardly"
        NameSS="Dastardly"

        [Rank2]
        Name="Courageous"
        NameSS="Courageous"

        [Rank3]
        Name="Beautiful"
        NameSS="Beautiful"

        [Rank4]
        Name="Amazing"
        NameSS="Amazing"

        [Rank5]
        Name="Satisfying"
        NameSS="Super Sonic Style"
  ```

  You can also do this for [**Properties**](https://github.com/thej01/SF-Chaos-Polarity/tree/main/wiki/Properties%20Template)

  ```
    Code "No more attack changes" by "thej01"
    //
        #lib "HMM"
        #lib "PolarityAPI"

        // Get Chaos Polarity mod data
        static HMM.Mod PolarityMod = HMM.GetModByID("thej01_ChaosPolarity");
    //
    {
        // PolarityMod will be null if Chaos Polarity is not installed/enabled.
        if (PolarityMod != null)
        {
            // Redirect moves.ini paths to this mod folder for each difficulty using this mods ModID
            PolarityAPI.Paths.Easy.moves.ModName = "thej01_no_more_attack_changes";
            PolarityAPI.Paths.Normal.moves.ModName = "thej01_no_more_attack_changes";
            PolarityAPI.Paths.Hard.moves.ModName = "thej01_no_more_attack_changes";
            PolarityAPI.Paths.Extreme.moves.ModName = "thej01_no_more_attack_changes";
        }
    }
  ```

  This code replaces the `moves.ini` file for _all_ difficulties, with one that has

  ```
        [Main]
        IsEnabled=false
  ```

  instead of

  ```
        [Main]
        IsEnabled=true
  ```

  If you need to, download the [**Localization**](https://github.com/thej01/SF-Chaos-Polarity/tree/main/wiki/Localization%20Template) template here, and the [**Properties**](https://github.com/thej01/SF-Chaos-Polarity/tree/main/wiki/Properties%20Template) template here.

# Disabling text
You can disable certain _Text Replacements_ with PolarityAPI.

Here's an example patch:
```
Patch "Chaos Polarity Text Override" by "thej01"
//
    #lib "HMM"
    #lib "Converse"
    #lib "PolarityAPI"

    // Get Chaos Polarity mod data using the ModID for Chaos Polarity
    static HMM.Mod PolarityMod = HMM.GetModByID("thej01_ChaosPolarity");
//
{
    // PolarityMod will be null if Chaos Polarity is not installed/enabled.
    if (PolarityMod != null)
    {
        // Disable chaos polarity's text change for the SS2 transformation
        PolarityAPI.TextData.SS2TransformationText.Disable();
        
        // Replace it with our own!
        Converse.Redirect(PolarityAPI.TextData.SS2TransformationText.key, "This is some cool text!");
    }
}
```
This patch disables the text replace for the SS2 transformation tooltip, and changes the text to... "This is some cool text!"

You can download this patch template [here!](https://github.com/thej01/SF-Chaos-Polarity/tree/main/wiki/Text%20Override%20Template)