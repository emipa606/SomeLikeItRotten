# GitHub Copilot Instructions for Some Like It Rotten

## Mod Overview and Purpose
**Mod Name:** Some Like It Rotten  
**Display Name:** Some Like It Rotten  
**Author:** Mlie  
**Package ID:** Mlie.SomeLikeItRotten  
**Parser:** Tree-sitter / OK  
**Dependencies:** brrainz.harmony

### Description
Some creatures can now eat rotting corpses. This mod enables the consumption of rotting or dessicated corpses, making them eatable by all pawns. However, only specific creatures defined in the settings will actively consume them without risking food poisoning. 

- **Rotting Corpse Nutrition:** 50% of original nutrition value
- **Dessicated Corpse Nutrition:** 25% of original nutrition value

This mod is compatible with saved games and supports all creatures/races. It serves as a companion mod to the Rats! mod, allowing users to manage their corpses through a rat farm.

## Key Features and Systems
1. **Corpse Consumption:**
   - Rotting and dessicated corpses are now ingestible.
   - Specific creatures can be configured to consume these corpses without getting food poisoning.

2. **Nutrition Adjustments:**
   - Rotting corpses have 50% of their original nutrition value.
   - Dessicated corpses have 25% of their original nutrition value.

3. **Settings Interface:**
   - Users can configure which creatures can consume rotting and dessicated corpses.

4. **Compatibility:**
   - Works with saved games.
   - Supports all creatures and races in RimWorld.

## Coding Patterns and Conventions
1. **Harmony Patching:**
   - Harmony is used for patching existing RimWorld methods.
   - Patches are defined in C# files and XML files.

2. **File Structure:**
   - **C# Files:**
     - `Corpse_IngestibleNow.cs`: Contains the logic for making corpses ingestible.
     - `FoodUtility_AddFoodPoisoningHediff.cs`: Modifies the food poisoning hediff logic.
     - `FoodUtility_TryFindBestFoodSourceFor.cs`: Adjusts the best food source logic.
     - `SomeLikeItRotten.cs`: Contains core mod logic and settings.
     - `SomeLikeItRottenMod.cs`: Handles mod settings and GUI.
   - **XML Files:**
     - `Nutrition_statdef.xml`: Defines nutrition adjustments for rotting corpses.

3. **Method Naming:**
   - Use descriptive method names that clearly indicate their purpose.
   - Prefix and postfix methods are used for Harmony patches.

4. **Code Comments:**
   - Add comments to explain complex logic or important decisions.
   - Document changes and improvements made to the original RimWorld code.

5. **Constants and Configuration:**
   - Use constants for fixed values to enhance code readability and maintainability.
   - Store configurable settings in the mod's settings class.

## XML Integration
The mod uses XML to define patches and adjustments to RimWorld's data. This section explains how the XML files are integrated into the mod:

1. **Nutrition_statdef.xml:**
   - Located in the `Patches` folder.
   - Defines the nutrition adjustments for rotting corpses.
   - Example:
     xml
     <StatDef Name="Nutrition" defName="Nutrition">
       <statFactors>
         <StatFactor name="RottingCorpseFactor" value="0.5" />
         <StatFactor name="DessicatedCorpseFactor" value="0.25" />
       </statFactors>
     </StatDef>
     

2. **Harmony Patching with XML:**
   - XML files are used to specify which methods to patch.
   - Harmony patches are then applied in the corresponding C# files.

3. **Ensure XML Files are Correctly Loaded:**
   - Verify that XML files are correctly placed and loaded by the mod.
   - Use RimWorld's modding API to handle XML data.

## Harmony Patching
Harmony is a powerful tool for modding RimWorld. This section provides guidelines for using Harmony patches in the mod:

1. **Prefix and Postfix Methods:**
   - **Prefix Methods:** Run before the original method. Use them to modify input parameters or prevent the original method from executing.
   - **Postfix Methods:** Run after the original method. Use them to modify return values or perform additional actions.

2. **Example Prefix Method:**
   csharp
   public class FoodUtility_AddFoodPoisoningHediff
   {
       public static bool Prefix(Pawn eater, Thing food, HediffDef hediffDef, int count)
       {
           // Custom logic to prevent food poisoning for specific creatures
           if (SomeLikeItRotten.CanEat(eater, food))
           {
               return false; // Prevent the original method from executing
           }
           return true; // Continue with the original method
       }
   }
   

3. **Example Postfix Method:**
   csharp
   public class Corpse_IngestibleNow
   {
       public static void Postfix(Corpse __instance)
       {
           // Custom logic to make corpses ingestible
           __instance.IngestibleNow = true;
       }
   }
   

4. **Ensure Harmony is Properly Initialized:**
   - Initialize Harmony in the mod's main class.
   - Example:
     csharp
     public class SomeLikeItRotten : Mod
     {
         public SomeLikeItRotten(ModContentPack content) : base(content)
         {
             Harmony harmony = new Harmony("Mlie.SomeLikeItRotten");
             harmony.PatchAll(Assembly.GetExecutingAssembly());
         }
     }
     

## Suggestions for Copilot
Here are some suggestions for using GitHub Copilot when working on the Some Like It Rotten mod:

1. **Generate Harmony Patches:**
   - Use Copilot to generate the structure for Harmony prefix and postfix methods.
   - Example:
     csharp
     public class MyPatch
     {
         public static bool Prefix(Parameters)
         {
             // Custom logic
             return true;
         }

         public static void Postfix(Parameters, ReturnValues)
         {
             // Custom logic
         }
     }
     

2. **Code Snippets for XML Files:**
   - Use Copilot to generate XML snippets for defining patches and adjustments.
   - Example:
     xml
     <StatDef Name="Nutrition" defName="Nutrition">
       <statFactors>
         <StatFactor name="MyFactor" value="0.5" />
       </statFactors>
     </StatDef>
     

3. **Settings GUI:**
   - Use Copilot to generate code for the mod's settings GUI.
   - Example:
     csharp
     public void DoSettingsWindowContents(Rect inRect)
     {
         Listing_Standard listing = new Listing_Standard();
         listing.Begin(inRect);
         listing.CheckboxLabeled("Enable Corpse Consumption", ref SomeLikeItRotten.Settings.EnableCorpseConsumption);
         listing.End();
     }
     

4. **Documentation and Comments:**
   - Use Copilot to generate comments and documentation for complex methods.
   - Example:
     csharp
     // This method checks if a pawn can eat a specific food
     public static bool CanEat(Pawn eater, Thing food)
     {
         // Custom logic
         return true;
     }
     

5. **Debugging and Logging:**
   - Use Copilot to generate code for debugging and logging.
   - Example:
     csharp
     public void SomeLikeItRotten()
     {
         Log.Message("Some Like It Rotten mod initialized");
         // Additional initialization code
     }
     

By following these guidelines and suggestions, you can effectively utilize GitHub Copilot to enhance your modding experience for Some Like It Rotten.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

