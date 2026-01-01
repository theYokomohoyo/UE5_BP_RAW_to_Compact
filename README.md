# 🔷 Unreal Blueprint Data Compactor

A lightweight, browser-based tool for converting verbose Unreal Engine Blueprint exports into compact, LLM-friendly format. Perfect for using Claude, ChatGPT, or other AI assistants to help convert Blueprints to C++.

## 🎯 Why Use This?

When you copy Blueprint nodes from Unreal Engine, you get thousands of lines of verbose XML-like text that's difficult for AI models to process effectively. This tool compresses that data by **70-90%** while preserving all the critical information needed for code conversion.

**Before** (2,847 characters):
```
Begin Object Class=/Script/BlueprintGraph.K2Node_CallFunction Name="K2Node_CallFunction_123"
   FunctionReference=(MemberParent="/Script/CoreUObject.Class'/Script/Engine.ActorComponent'",MemberName="CreateDefaultSubobject")
   NodePosX=256
   NodePosY=128
   NodeGuid=ABC123DEF456789...
   CustomProperties Pin (PinId=..., PinName="execute", PinType.PinCategory="exec"...)
   CustomProperties Pin (PinId=..., PinName="then", Direction="EGPD_Output"...)
   ...hundreds more lines...
End Object
```

**After** (347 characters):
```
Call:CreateDefaultSubobject(Class=CharacterMoverComponent, Target=ActorComponent)
  → Set:@CharacterMover
  → Call:SetComponentTickEnabled(bEnabled=false)
```

## ✨ Features

- **70-90% size reduction** - Makes Blueprint data processable by LLMs within token limits
- **Preserves critical data** - Keeps all execution flow, parameters, and connections
- **Zero data loss** - Now correctly preserves complex structures (TMap, TArray, nested structs)
- **Browser-based** - No installation, works offline, 100% client-side
- **Clean output** - Removes GUIDs, positions, and redundant metadata
- **LLM-ready prompts** - One-click copy with conversion instructions included

## 🚀 Quick Start

1. **Download** the file
2. **Open** it in any modern browser (Chrome, Firefox, Edge, Safari)
3. **Copy** your Blueprint nodes in Unreal Editor:
   - Select nodes in Blueprint graph
   - Right-click → Copy (or Ctrl+C)
4. **Paste** into the left panel
5. **Click** "Convert" (or Ctrl+Enter)
6. **Copy** the compact output for use with AI assistants

## 📖 How to Use

### Basic Workflow

1. **In Unreal Engine:**
   - Open your Blueprint
   - Select the nodes you want to convert
   - Right-click → Copy (or Ctrl+C)

2. **In the Converter:**
   - Paste the copied text into the left panel
   - Click "Convert" or press Ctrl+Enter
   - Review the compact output in the right panel

3. **With AI Assistants:**
   - Click "Copy with LLM Prompt" to get output + conversion instructions
   - Paste into Claude, ChatGPT, or your preferred AI
   - Get clean C++ code generated from your Blueprints

### Conversion Options

- **Include Node Positions** - Keep X/Y coordinates (useful for debugging graph layout)
- **Include Node GUIDs** - Keep unique identifiers (rarely needed)
- **Verbose Output** - Show data flow connections and additional details

### What Gets Cleaned Up

✅ **Removed (reduces noise):**
- GUIDs and unique identifiers (unless requested)
- Node positions and layout data (unless requested)
- Default/trivial parameter values
- Redundant pin metadata
- Long type paths

✅ **Preserved (essential data):**
- Execution flow (→ arrows)
- Function calls and their parameters
- Variable references (@VariableName)
- Non-default parameter values
- **Complete structured data (TMap, TArray, complex structs)** ← Fixed!
- Event connections
- Data type information

## 🔧 Output Format

The converter produces clean, hierarchical output:

```
# Events
Event:BeginPlay
  → Call:CreateDefaultSubobject(Class=CharacterMoverComponent)
  → Set:@CharacterMover(TargetArmLength=400)
  → Call:SetComponentTickEnabled(bEnabled=false)

Event:Tick
  → Get:@CharacterMover
  → Call:GetVelocity
  [ReturnValue] → Set:@CurrentSpeed

# Nodes
Call:AddControllerYawInput(Val=1.5, Target=PlayerController)
Branch:IfThenElse
  → Call:PlayAnimation(Animation=JumpAnim)
  → Call:StopAnimation
```

### Node Type Conversions

| Unreal Blueprint Node | Compact Format |
|----------------------|----------------|
| K2Node_Event | Event:EventName |
| K2Node_CallFunction | Call:FunctionName |
| K2Node_VariableGet | Get:@VariableName |
| K2Node_VariableSet | Set:@VariableName |
| K2Node_IfThenElse | Branch:IfThenElse |
| K2Node_DynamicCast | Cast:ClassName |
| K2Node_MacroInstance | Macro:MacroName |

## 🐛 Recent Fixes

**v1.1 (Latest)** - Fixed critical data truncation bug:
- ✅ Now preserves complete TMap structures (e.g., MovementModeMap with all entries)
- ✅ Maintains full nested struct values (e.g., CharacterDefaultInputs)
- ✅ Increased truncation limit for simple strings (50→80 chars)
- ✅ Smart detection: only truncates simple strings, never structured data

**Previous issue:** Complex data like `MovementModeMap: TMap<name, enum>` would be truncated after the first entry, losing critical data needed for reconstruction.

## 🎓 Use Cases

### 1. Blueprint → C++ Conversion
Convert Blueprint logic to C++ with AI assistance:
```
1. Copy Blueprint nodes
2. Run through converter
3. Use "Copy with LLM Prompt"
4. Paste into Claude/ChatGPT
5. Get production-ready C++ code
```

### 2. Code Review & Documentation
Create readable documentation of complex Blueprint graphs:
```
1. Convert large Blueprint systems
2. Share compact format with team
3. Much easier to review than screenshots
4. Version control friendly (text, not images)
```

### 3. Debugging & Analysis
Understand Blueprint execution flow:
```
1. Extract problematic section
2. Convert to compact format
3. Analyze execution paths
4. Identify logic issues
```

## 🔒 Privacy & Security

- **100% client-side** - No data sent to any server
- **No tracking** - No analytics, cookies, or external requests
- **Offline capable** - Works without internet connection
- **Open source** - Inspect the code yourself

## 🛠️ Technical Details

### Browser Requirements
- Modern JavaScript (ES6+)
- No external dependencies
- Works on all major browsers:
  - Chrome/Edge 90+
  - Firefox 88+
  - Safari 14+

### Data Processing
The converter uses regex-based parsing to:
1. Extract node definitions from Blueprint text
2. Parse pins, connections, and properties
3. Clean redundant metadata
4. Format output in human-readable structure

### Architecture
```
Input (Raw Blueprint Text)
    ↓
Parser (Regex extraction)
    ↓
Node Objects (Structured data)
    ↓
Formatter (Compact representation)
    ↓
Output (Clean text)
```

## 📊 Performance

- **Small graphs** (<50 nodes): Instant (<100ms)
- **Medium graphs** (50-200 nodes): Very fast (<500ms)
- **Large graphs** (200+ nodes): Fast (1-2 seconds)
- **Very large graphs** (500+ nodes): Still quick (3-10 seconds)

Tested on:
- Chrome 120 on M1 Mac
- Firefox 121 on Windows 11
- Safari 17 on macOS Sonoma

## 🤝 Contributing

Found a bug? Have a feature request? Here's how to help:

1. **Report Issues**: Open an issue with:
   - Sample Blueprint text (anonymized if needed)
   - Expected vs actual output
   - Browser/OS information

2. **Submit Improvements**: 
   - Fork the repository
   - Make your changes
   - Test with real Blueprint data
   - Submit a pull request

3. **Share Use Cases**: Let us know how you're using the tool!

## 📋 Compatibility

### Tested Unreal Engine Versions
- ✅ Unreal Engine 5.7
- ✅ Unreal Engine 5.6
- ✅ Unreal Engine 5.5
- ✅ Unreal Engine 5.4
- ⚠️ UE4: Should work but not extensively tested

### Tested Blueprint Types
- ✅ Event Graphs
- ✅ Function Graphs  
- ✅ Macro Graphs
- ✅ Animation Blueprints
- ✅ Widget Blueprints
- ✅ Character/Pawn Blueprints

## ❓ FAQ

**Q: Why does my output look incomplete?**  
A: The converter skips trivial default values to reduce noise. Enable "Verbose Output" to see everything.

**Q: Can I convert entire Blueprint classes?**  
A: Yes, but you have to make sure you copy every functions/Component/variables manually or using a custom tool. 

**Q: Does this work with C++ Blueprints?**  
A: Yes! Works with any Blueprint graph, including Blueprint Function Libraries.

**Q: Will this replace my Blueprint data?**  
A: No, it's read-only. Your original Blueprint is never modified.

**Q: Can I use this commercially?**  
A: Yes!

## 📜 License

See LICENSE file for details


---

**Made with ❤️ for Unreal Engine developers who want to leverage AI for Blueprint → C++ conversion**

*Last updated: December 2025*
