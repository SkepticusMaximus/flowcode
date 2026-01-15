# FlowCode IDE White Paper
## Visual Programming Environment for Non-Programmers

---

## 1. Vision Statement

FlowCode is a visual programming environment that enables non-programmers to create software through flowcharts, spreadsheets, and GUI design tools. By combining familiar visual paradigms with AI-powered code generation, FlowCode democratizes software development, making it accessible to educators, small business owners, hobbyists, and students.

### Target Users

FlowCode is designed for people who can think logically but haven't learned programming syntax - educators, small business owners, hobbyists, students. If you can plan a process, follow a recipe, or create a spreadsheet formula, you can use FlowCode. No prior programming experience required.

### Core Philosophy

- Programming should be accessible to everyone with logical thinking skills
- Visual representations are more intuitive than text-based syntax
- Documentation comes first - it IS the specification
- Documentation authoring must be as accessible as the tool itself (WYSIWYG)
- Open source ensures freedom and community ownership
- Tools should meet users where they are, not force adoption of alien paradigms

---

## 2. Architecture Overview

FlowCode integrates three mature open source components into a unified development environment:

### Component Selection

**Dia (Flowcharting)**
- GPL licensed, part of GNOME ecosystem
- XML-based file format (easy to parse programmatically)
- Extensive flowchart symbol libraries
- Python scripting support for extensibility

**Gnumeric (Spreadsheet)**
- GPL licensed, actively maintained
- Native XML format compressed with gzip
- Excellent formula compatibility
- Lightweight and performant

**Cambalache (GUI Designer)**
- LGPL-2.1 licensed, modern GTK 4 support
- Replacement for end-of-life Glade
- Outputs standard GtkBuilder XML format
- Active development, contemporary architecture

### Integration Architecture

```
┌─────────────────────────────────────────────┐
│          FlowCode IDE Main Window           │
├───────────────┬─────────────┬───────────────┤
│   Flowchart   │ Spreadsheet │ GUI Designer  │
│   (Dia)       │ (Gnumeric)  │ (Cambalache)  │
│               │             │               │
│  Program      │  Variables  │  Interface    │
│  Logic        │  & Data     │  Design       │
└───────┬───────┴──────┬──────┴───────┬───────┘
        │              │              │
        └──────────────┼──────────────┘
                       ↓
              ┌────────────────┐
              │  XML Parsers   │
              └────────┬───────┘
                       ↓
              ┌────────────────┐
              │ Semantic       │
              │ Analyzer       │
              └────────┬───────┘
                       ↓
              ┌────────────────┐
              │  AI Model      │
              │  (MiniMind)    │
              └────────┬───────┘
                       ↓
              ┌────────────────┐
              │ Python Code    │
              │ Generator      │
              └────────┬───────┘
                       ↓
            Executable Python Program
```

---

## 3. Visual Programming Language Specification

FlowCode 1.0 targets **Python 3.10+** as its code generation language.

Each visual element in the FlowCode IDE maps directly to Python constructs. The following reference defines the complete visual programming language.

### Core Principles

1. **One symbol = One construct**: No ambiguous mappings
2. **Type-safe connections**: Color-coded lines enforce data type compatibility
3. **Hierarchical abstraction**: Functions collapse to hide complexity
4. **Live spreadsheet integration**: Every variable optionally maps to a cell
5. **Real-time debugging**: Visual execution flow with live values

---

### Visual Element Reference

#### 1. PROCESS BLOCK (Rectangle)

**Visual**: Standard rectangle with text inside  
**Conceptual**: A single statement or expression  

**Python Generated**:
```python
# Assignment
variable_name = expression

# Method call
object.method(arguments)

# Expression evaluation
result = calculate_something()
```

**Spreadsheet Integration**: If the process references a formula, it pulls from the corresponding cell:
- Cell B5 contains `=A1 * A2`
- Generates: `B5 = A1 * A2`

---

#### 2. DECISION BLOCK (Diamond)

**Visual**: Diamond shape with condition text, two exit paths labeled True/False or Yes/No  
**Conceptual**: Conditional branching  

**Python Generated**:
```python
if condition:
    # True path code
else:
    # False path code
```

**Multi-way Decision**:
```python
if condition1:
    # path 1
elif condition2:
    # path 2
else:
    # default path
```

**Connection Lines**: 
- Green line = True path (data type: boolean True)
- Red line = False path (data type: boolean False)

---

#### 3. LOOP BLOCK - WHILE (Hexagon)

**Visual**: Hexagon with condition at top  
**Conceptual**: Test-first loop  

**Python Generated**:
```python
while condition:
    # loop body
    # increment/update statements
```

**Spreadsheet Integration**: Counter variables can reference cells
- Cell A1 tracks loop counter
- `while A1 < 10:` with `A1 += 1` inside

---

#### 4. LOOP BLOCK - FOR (Hexagon with range notation)

**Visual**: Hexagon showing `for item in collection`  
**Conceptual**: Iterate over sequence  

**Python Generated**:
```python
for item in collection:
    # loop body

# Or with range
for i in range(start, end, step):
    # loop body
```

**Connection Line**: Orange/brown = iterator data type (list, range, etc.)

---

#### 5. INPUT/OUTPUT BLOCK (Parallelogram)

**Visual**: Parallelogram slanted right for input, left for output  
**Conceptual**: Data enters or exits the program  

**Python Generated**:

Input:
```python
variable = input("Prompt text: ")
# Or with type conversion
variable = int(input("Enter number: "))
```

Output:
```python
print(variable)
print(f"Result: {variable}")
```

**Connection Lines**: 
- Blue line = text/string data
- Purple line = numeric data
- Yellow line = mixed/complex data

---

#### 6. FUNCTION/CODE BLOCK (Rounded Rectangle with Header Sections)

**Visual Structure**:
```
┌─────────────────────────────┐
│ Function Name               │ ← Title bar
├─────────────────────────────┤
│ def calculate_total(price,  │ ← Definition/signature
│     quantity, tax_rate)     │
├─────────────────────────────┤
│ Calculates final price      │ ← Purpose summary
│ including tax               │
│                             │
│ [Collapsed - click to zoom] │ ← Abstraction indicator
│                             │
├─────────────────────────────┤
│ Returns: total (float)      │ ← Return value bar
└─────────────────────────────┘
```

**Python Generated**:
```python
def calculate_total(price, quantity, tax_rate):
    """Calculates final price including tax"""
    subtotal = price * quantity
    tax = subtotal * tax_rate
    total = subtotal + tax
    return total
```

**Zoomed In View**: Double-click reveals internal flowchart
- Shows the detailed logic inside the function
- Breadcrumb navigation shows you're inside `calculate_total()`
- Can nest functions within functions

**Connection Lines**:
- **Incoming lines** = parameters (labeled with param names)
- **Outgoing line** = return value (labeled with return type)
- Color coding by data type:
  - Purple = float/numeric
  - Blue = string
  - Green = boolean
  - Orange = list/array
  - Gray = None/void
  - Magenta = custom object/dict

---

#### 7. DATA BLOCK (Cylinder)

**Visual**: Cylinder shape  
**Conceptual**: Persistent data storage  

**Python Generated**:
```python
# Reading
with open('filename.txt', 'r') as file:
    data = file.read()

# Writing
with open('filename.txt', 'w') as file:
    file.write(data)

# Database
import sqlite3
conn = sqlite3.connect('database.db')
```

**Spreadsheet Integration**: 
- CSV files map directly to spreadsheet data
- Cell ranges can represent database query results

---

#### 8. CONNECTOR (Small Circle)

**Visual**: Small numbered circle  
**Conceptual**: Jump to another part of flowchart (avoid crossing lines)  
**Python**: No direct code - structural only for visual clarity

---

#### 9. START/END (Rounded Rectangle - Terminator)

**Visual**: Pill-shaped or stadium-shaped  
**Conceptual**: Program entry/exit points  

**Python Generated**:

Start:
```python
# Main program entry
if __name__ == "__main__":
```

End:
```python
    # Program terminates
    exit(0)
```

---

### Spreadsheet Cell Integration

#### Variable-to-Cell Mapping

Every variable has an optional associated spreadsheet cell address displayed in small text:

**Visual**:
```
┌──────────────────┐
│ price = 10.50    │
│ [C3]             │ ← Cell reference
└──────────────────┘
```

**Benefits**:
1. **Formula Integration**: Cells containing formulas generate equivalent Python
   - Excel: `=SUM(A1:A10)` → Python: `total = sum(A1_A10_range)`
   
2. **Data Tables**: Cell ranges become lists or pandas DataFrames
   - Range `A1:A10` → `data_list = [A1, A2, ..., A10]`

3. **Visual Reference**: Users can see where data "lives" in conceptual memory

#### Pointer/Array Analog

Python doesn't have C-style pointers, but **lists and references** work similarly:

**Array (List in Python)**:
```python
# Spreadsheet column A1:A5 becomes list
items = [A1, A2, A3, A4, A5]

# Access by index
first_item = items[0]  # Like C: array[0]

# Modify
items[2] = new_value   # Like C: array[2] = new_value
```

**Reference Behavior** (Python's automatic "pointer-like" behavior):
```python
# Lists are passed by reference automatically
def modify_list(data_list):
    data_list.append(100)  # Modifies original

my_list = [1, 2, 3]
modify_list(my_list)
# my_list is now [1, 2, 3, 100]
```

**Visual Representation**: 
- Cell ranges appear as array symbols in flowchart
- Lines connecting them show "reference" (dotted line style?)
- No explicit pointer manipulation needed - Python handles it

---

### Advanced Features

#### Real-Time Debugging Visualization

**During Test/Debug Mode**:

1. **Highlighted Execution Path**:
   - Current statement has **pulsing border**
   - Completed statements have **green checkmark**
   - Next statement has **yellow glow**

2. **Live Value Display**:
   ```
   ┌──────────────────────┐
   │ total = price * qty  │
   │ [C5] = 150.00 ✓      │ ← Live value shown
   └──────────────────────┘
   ```

3. **Breakpoint Markers**:
   - Red dot on any block = breakpoint
   - Program pauses, shows all variable values in spreadsheet

4. **Step Controls**:
   - **Step Into**: Enter function detail view
   - **Step Over**: Execute function without zooming
   - **Step Out**: Return to calling scope

#### Connection Line Color Coding

**Data Type Colors**:
- **Blue** = String (`str`)
- **Purple** = Integer/Float (`int`, `float`)
- **Green** = Boolean (`bool`)
- **Orange** = List (`list`)
- **Brown** = Dictionary (`dict`)
- **Cyan** = Tuple (`tuple`)
- **Magenta** = Custom Object/Class
- **Gray** = None/Null
- **Rainbow/Multi** = Mixed/Any type

**Line Thickness** = Data flow volume/importance:
- Thin = single value
- Medium = small collection
- Thick = large dataset

---

## 4. Target Language Rationale

### Why Python 3.10+

Python is the ideal first target language for FlowCode because:

1. **Beginner-friendly syntax**: Readable keywords, minimal punctuation, English-like structure
2. **Indentation-based blocks**: Natural mapping to flowchart hierarchy
3. **Rich ecosystem**: Libraries for web, data, GUI, automation - covers user needs
4. **Strong AI training**: Language models have extensive Python knowledge
5. **Universal applicability**: Suitable for both example use cases (recipe app, trading card exchange)

### Language Characteristics

- **Dynamic typing**: No type declarations needed (reduces complexity)
- **Automatic memory management**: No pointers or manual allocation
- **First-class functions**: Natural mapping to function blocks
- **List comprehensions**: Advanced feature for power users
- **Exception handling**: Built-in error management

### Future Language Support

Version 2.0 may add JavaScript for web applications. Version 3.0 could add compiled languages. Starting with Python provides the fastest path to a working system while serving the target audience effectively.

---

## 5. Technical Architecture Details

### The AI "Compiler" Pipeline

FlowCode doesn't use a traditional compiler. Instead, it follows this flow:

```
User Creates Visual Program
         ↓
Three XML Files Generated:
  • Dia flowchart (.dia)
  • Gnumeric spreadsheet (.gnumeric)
  • Cambalache GUI (.ui)
         ↓
XML Parser Layer
  • Extracts flowchart structure (nodes, connections, hierarchy)
  • Extracts spreadsheet formulas and data
  • Extracts GUI widget definitions and event bindings
         ↓
Semantic Analyzer
  • Maps flowchart symbols to code constructs
  • Resolves variable references between components
  • Validates data flow and type consistency
         ↓
AI Model (Local LLM)
  • Takes structured representation
  • Generates idiomatic Python code
  • Applies best practices and error handling
         ↓
Code Generator
  • Assembles complete Python program
  • Links GUI events to flowchart functions
  • Integrates spreadsheet calculations
         ↓
Output: Executable Python File
```

### XML Parsing Strategy

**Dia Flowchart XML Structure:**
```xml
<dia:diagram>
  <dia:layer>
    <dia:object type="Flowchart - Box">
      <dia:attribute name="text">
        <dia:string>total = price * quantity</dia:string>
      </dia:attribute>
    </dia:object>
    <dia:object type="Flowchart - Decision">
      <!-- Diamond shape with condition -->
    </dia:object>
  </dia:layer>
</dia:diagram>
```

Parser identifies:
- Object types (box = process, diamond = decision)
- Text content (the actual code/condition)
- Connections between objects (program flow)
- Hierarchy (nested functions via layers)

**Gnumeric XML Structure:**
```xml
<Sheet>
  <Cells>
    <Cell Row="0" Col="0" ValueType="60">Alice</Cell>
    <Cell Row="0" Col="1" ValueType="40">30</Cell>
    <Cell Row="0" Col="2" ValueType="40" ExprID="0">
      =B1*1.1
    </Cell>
  </Cells>
</Sheet>
```

Parser extracts:
- Cell addresses (Row/Col → A1 notation)
- Values vs formulas
- Formula expressions (convert to Python)
- Data types

**Cambalache/GtkBuilder XML:**
```xml
<interface>
  <object class="GtkButton" id="submit_button">
    <property name="label">Calculate Total</property>
    <signal name="clicked" handler="on_submit_clicked"/>
  </object>
</interface>
```

Parser maps:
- Widgets to Python objects
- Event handlers to flowchart functions
- Properties to initialization code

### Code Generation Pipeline

1. **Parse Phase**: Extract all three XML files into intermediate representation (IR)
2. **Link Phase**: Connect GUI events → functions, variables → cells
3. **Validate Phase**: Check for undefined variables, type mismatches, unreachable code
4. **AI Enhancement Phase**: LLM polishes code, adds error handling, optimizes
5. **Assembly Phase**: Generate final Python file with proper imports, structure
6. **Test Phase**: Syntax check, optional unit test generation

**Critical Design Decision**: The AI model doesn't work from scratch. It receives:
- Structured data (not raw XML)
- Explicit mappings (symbol → Python construct)
- Context (entire program structure)

This makes AI generation reliable and deterministic. The model fills in details, not inventing the architecture.

---

## 6. AI Model Selection & Training

### Recommended Model: MiniMind

**MiniMind** is an ultra-lightweight, open-source large language model that is 1/7,000 the size of GPT-3, making it feasible to train on a single consumer GPU.

**Key Features**:
- Built from scratch in native PyTorch
- Complete training pipeline included (MoE, data cleaning, pre-training, SFT, LoRA, DPO, distillation)
- Vision-multimodal variant (MiniMind-V) available
- Emphasizes hands-on learning and democratized access
- Open source license (GPL-compatible)

**Why MiniMind for FlowCode**:

1. **Extreme lightweight nature**: Runs on modest hardware (16GB RAM), making FlowCode accessible to users without powerful machines
2. **Complete transparency**: Built from scratch in PyTorch without high-level abstractions - full visibility into architecture
3. **Included training pipeline**: All tools needed for fine-tuning included (SFT, LoRA, DPO)
4. **Domain specialization**: Smaller model can be fine-tuned specifically for flowchart → Python task
5. **MoE architecture**: Mixture of Experts allows specialization (one expert for control flow, one for formulas, one for GUI events)
6. **Rapid iteration**: Can retrain on single consumer GPU without expensive cloud compute
7. **Aligned philosophy**: Democratizing AI mirrors FlowCode's goal of democratizing programming

### Fine-Tuning Strategy

FlowCode needs the model to understand domain-specific patterns:

**Training Data Creation:**
1. Hand-craft 500-1000 examples of:
   - Flowchart XML → Python code
   - Spreadsheet formula → Python expression
   - Common patterns (loops, conditions, functions)

2. Format as instruction-tuning pairs:
```
Input: <dia:object type="Flowchart - Decision">
         <text>temperature > 30</text>
       </dia:object>
       [True branch leads to: print("Hot!")]
       [False branch leads to: print("Not hot")]

Output: if temperature > 30:
            print("Hot!")
        else:
            print("Not hot")
```

3. Use LoRA (Low-Rank Adaptation) for efficient fine-tuning
   - Don't retrain entire model (expensive)
   - Train small adapter layers (cheap, fast)
   - Preserves base model's general knowledge

**Training Infrastructure:**
- Single GPU (RTX 3090 or similar) sufficient
- ~1-2 days training time for initial fine-tune
- Iterative improvement as users report issues

### Inference Strategy

**Local Inference** (preferred for v1.0):
- Use llama.cpp or similar for efficient CPU/GPU inference
- Quantization (4-bit or 8-bit) reduces memory needs
- User runs model on their own machine
- No API costs, no privacy concerns, no rate limits

**Advantages:**
- Works offline
- No data leaves user's machine
- No ongoing costs
- Truly libre software

**Disadvantages:**
- Requires decent hardware (8GB+ RAM minimum)
- Slower generation on older machines
- Larger initial download (~5GB model file)

**Future: Hybrid Approach**
- Local inference as default
- Optional cloud API for lower-end hardware
- Self-hosted inference server for organizations

### Model Distribution

Package quantized model with FlowCode installer:
- GGUF format (llama.cpp compatible)
- 4-bit quantization (~4GB file)
- Included in repo or downloaded on first run
- Updates distributed via standard package management

---

## 7. Documentation-First Development

### Philosophy

Documentation is not just a **first-class deliverable** - it is the **starting point** for all feature development. Every feature begins with its help documentation written in plain English, which then serves as:

1. **Specification for developers** - Clear description of intended behavior
2. **AI prompt for boilerplate** - Paste into LLM to generate initial code
3. **User reference** - Already complete when feature ships
4. **Shared truth** - Everyone (users, developers, AI) works from same text

### Documentation-Driven Development Workflow

```
1. Contributor writes help doc in WYSIWYG editor
   ↓
2. Help text serves as feature specification
   ↓
3. Paste help text into AI → generates boilerplate Python
   ↓
4. Import boilerplate into FlowCode → creates flowchart/spreadsheet/GUI
   ↓
5. Refine visual program in FlowCode IDE
   ↓
6. Export final Python code
   ↓
7. Documentation already exists (step 1)
```

**Critical Priority**: The WYSIWYG help authoring system is a **Priority #1 deliverable** for FlowCode v1.0. Without it, we undermine our own philosophy of democratized development.

### WYSIWYG Help Authoring System

**Tool Requirements:**

FlowCode needs a visual help editor that outputs to GNOME's Mallard XML format. The editor must:

- **Zero markup knowledge required** - Contributors write like they're using a word processor
- **Rich formatting** - Bold, italic, lists, links, images via toolbar buttons
- **Integrated with IDE** - Not a separate tool; built into FlowCode itself
- **Screenshot capture** - One-click image insertion from IDE
- **Cross-reference helper** - Visual link creation between help topics
- **Live preview** - See rendered output as you write
- **Export to Mallard XML** - Automatic conversion to GNOME standard format

**Implementation Options:**

**Option 1: Embedded Web Editor (Recommended for v1.0)**
- Integrate **CKEditor** or **TinyMCE** in GTK WebView
- Battle-tested WYSIWYG editing
- Custom export plugin for Mallard XML
- Familiar interface (like WordPress, Google Docs)
- Rapid implementation

**Option 2: Native GTK Editor (Future enhancement)**
- Purpose-built for FlowCode help authoring
- Deeper IDE integration
- Better performance
- More development effort

### Why WYSIWYG Matters

**The Philosophical Consistency:**

If we ask users to learn Markdown to write documentation, we're saying:
- "Learn this code-like syntax to document your code-free programs"
- This contradicts FlowCode's entire mission

If FlowCode developers must learn Markdown:
- We create a barrier to contribution
- We fail to dogfood our own principles
- We privilege programmers over domain experts

**The bottom line:** Writing script to produce text to produce codeless software undermines the goal. Documentation authoring should be as accessible as the tool itself.

### Blurring Developer/User Boundaries

Since FlowCode users ARE programmers (just visual ones), and documentation is written in plain English:

- **Beta testers** can suggest doc improvements → those become code improvements
- **Users** who find bugs can propose help text fixes → auto-generates corrected code
- **New contributors** start by writing help docs → learn system while documenting
- **AI assistants** read help text → generate consistent implementations
- **Domain experts** (teachers, chefs, small business owners) can contribute without coding

**Everyone speaks the same language: plain English** (or their natural language)

### Documentation Structure

```
docs/
├── user-guide/
│   ├── getting-started
│   ├── your-first-program
│   ├── flowchart-basics
│   ├── spreadsheet-integration
│   ├── gui-designer
│   └── debugging
├── language-reference/
│   ├── overview
│   ├── process-blocks
│   ├── decision-blocks
│   ├── loop-blocks
│   ├── function-blocks
│   ├── data-blocks
│   └── spreadsheet-cells
├── developer-guide/
│   ├── contributing
│   ├── architecture
│   ├── xml-parsing
│   ├── ai-model
│   └── testing
└── tutorials/
    ├── recipe-manager-app
    ├── trading-card-exchange
    └── calculator-app
```

*Note: Files have no extensions - they're created and edited in WYSIWYG editor, exported to Mallard XML automatically*

### Implementation Timeline

**Phase 1 (v1.0):** 
- Integrate CKEditor/TinyMCE into IDE
- Custom Mallard XML export plugin
- Basic help browser (Yelp integration)
- Core documentation written WYSIWYG

**Phase 2 (v1.5):**
- Enhanced editor with IDE-specific features
- Screenshot capture tool
- Cross-reference automation
- Multi-language support

**Phase 3 (v2.0):**
- Native GTK help editor (if needed)
- Interactive help (embedded examples)
- Community documentation platform
- AI-assisted doc generation from code

---

## 8. Collaborative Help-Wiki Architecture

### Vision: Documentation as Living Collaboration Hub

FlowCode's help system transcends traditional documentation by serving as the primary interface for community collaboration, feature specification, and development coordination. It combines the accessibility of Wikipedia, the version control of Git, and the integration of a modern development platform.

### The Help-Wiki-Repository Fusion

**Traditional Model (Fragmented):**
```
Documentation ← separate → Repository ← separate → Discussion
     ↓                         ↓                      ↓
  Out of date           Source of truth          Lost context
```

**FlowCode Model (Integrated):**
```
              WYSIWYG Help System
                     ↓
            [Live, Editable Wiki]
                     ↓
      Every help page is a collaboration space
                     ↓
  Documentation = Spec = Discussion = History
                     ↓
             Exports to Repository
```

### Core Architecture Components

#### 1. Backend: Forgejo (Self-Hosted Git Platform)

**Forgejo** is a hard fork of Gitea, fully open source (MIT license), actively developed, and community-driven.

**Built-in Features FlowCode Leverages:**
- Git repository hosting (version control for all help content)
- User authentication and management
- Wiki system (foundation for help pages)
- Issue tracker (discussion and bug reporting)
- Pull request workflow (proposed changes review)
- Permission management (read/write/merge controls)
- REST API (IDE integration)
- Self-hosted (no vendor lock-in, complete control)

**What FlowCode Adds:**
- WYSIWYG editor front-end (replaces Markdown editor)
- Mallard XML export pipeline (for offline help)
- IDE integration (edit help from within FlowCode)
- AI-assisted doc-to-code generation
- Status tracking (documented → implemented → tested)

#### 2. Three-Component System Architecture

```
┌──────────────────────────────────────┐
│   FlowCode IDE (User's Machine)     │
│                                      │
│  ┌───────────────────────────────┐  │
│  │  WYSIWYG Help Editor          │  │
│  │  (CKEditor/TinyMCE in GTK)    │  │
│  │                               │  │
│  │  • Rich text formatting       │  │
│  │  • Screenshot capture         │  │
│  │  • Cross-reference helper     │  │
│  │  • Live preview               │  │
│  └───────────┬───────────────────┘  │
│              │ Git commits to...    │
└──────────────┼──────────────────────┘
               ↓
┌──────────────────────────────────────┐
│  Forgejo Server (Self-hosted)        │
│  flowcode.example.com                │
│                                      │
│  Repository: flowcode-help/          │
│    ├── main/                         │
│    │   ├── user-guide/               │
│    │   ├── reference/                │
│    │   └── tutorials/                │
│    └── proposed/                     │
│        ├── edit-12345/               │
│        └── edit-12346/               │
│                                      │
│  Built-in Services:                  │
│    • User accounts & auth            │
│    • Permission control              │
│    • Issue tracker                   │
│    • Pull requests                   │
│    • Wiki renderer                   │
│    • Search                          │
└──────────────┼──────────────────────┘
               ↓ Exports to...
┌──────────────────────────────────────┐
│  User's Machine (Offline)            │
│                                      │
│  Yelp Help Browser                   │
│    • Reads Mallard XML               │
│    • Full-text search                │
│    • Works without internet          │
│    • Professional appearance         │
└──────────────────────────────────────┘
```

### Permission Model: Simple Yet Extensible

#### Three-Tier System (v1.0)

**1. ANONYMOUS**
- Read all published documentation
- Browse discussions
- Cannot edit or comment

**2. AUTHENTICATED** (Free signup, email verification)
- Edit help pages (creates proposed changes)
- Comment on discussions
- Submit bug reports
- All edits tracked with username and Git commit

**3. TRUSTED** (Earned automatically or invited)
- Merge proposed changes to main documentation
- Moderate spam/vandalism
- Close/reopen issues
- No special editing powers - moderation only

#### Auto-Promotion Algorithm

```python
# Users earn trust through quality contributions
if user.accepted_edits >= 10 and user.account_age_days > 30:
    user.promote_to_trusted()
    notify_user("You are now a trusted contributor!")
```

**Principles:**
- Contribution quality earns trust (Wikipedia model)
- No applications, voting, or politics
- Transparent criteria
- Reversible (spam results in demotion)

#### Why Git IS the Permission System

Every edit creates a Git commit:
```
commit 3a9f51e
Author: alice@example.com
Date:   Mon Dec 2 15:30:00 2025

    Clarify loop block exit conditions
    
    Users were confused about when while loops terminate.
    Added explicit examples with counter variables.

diff --git a/reference/loop-blocks.md b/reference/loop-blocks.md
@@ -15,3 +15,8 @@
 condition becomes False.
+
+Example: A loop with `while count < 10` will exit
+when count reaches 10, not when it exceeds 10.
```

**Benefits:**
- Full edit history (who changed what, when, why)
- Instant rollback of spam or errors
- Blame/credit attribution automatic
- Distributed backups (anyone can clone)
- Standard Git workflows work

### Help Page Structure

#### Metadata Header (YAML)

Every help page includes structured metadata:

```yaml
---
title: "Loop Blocks - While"
id: loop-block-while
category: language-reference
version: 1.2.0
status: complete          # documented | implemented | tested | complete
author: alice@example.com
contributors:
  - bob@example.com
  - carol@example.com
last_modified: 2025-12-01T15:30:00Z
related_code: 
  - src/parsers/loop_parser.py
  - src/generators/loop_generator.py
discussion: https://forgejo.example.com/flowcode/help/issues/42
keywords: [loop, while, iteration, condition]

# Future fields (reserved, not used in v1.0):
assigned_to: null         # Task assignment (v2.0)
complexity: null          # Effort estimation (v2.0)
dependencies: []          # Feature dependencies (v2.0)
sprint: null              # Project planning (v2.0)
---

# Loop Blocks - While

[Help content in rich text format...]
```

**Why This Matters:**
- Extensible: v2.0 can add fields without breaking v1.0 files
- Machine-readable: Scripts can process metadata
- Status tracking: See what's documented vs implemented
- Linkage: Connect docs to code automatically

### Collaborative Workflow

#### The Documentation-Driven Development Cycle

```
1. User/Contributor writes help page in WYSIWYG editor
   ↓
2. Help page describes desired feature behavior (the spec)
   ↓
3. Community discusses via Forgejo issues
   "Should we add parameter validation?"
   "What about error handling?"
   ↓
4. Agreement reached → help text finalized
   ↓
5. Developer copies help text → pastes into AI
   ↓
6. AI generates boilerplate Python code
   ↓
7. Developer imports to FlowCode, creates flowchart
   ↓
8. Refines visual program, exports final code
   ↓
9. Help page status auto-updates: "Implemented in v1.3.2"
   ↓
10. Documentation was already complete (step 1)
```

#### User Contribution Paths

**Path 1: Documentation Contributor**
- Writes/improves help pages
- No coding required
- Learns system by documenting it
- May graduate to testing/development

**Path 2: Bug Reporter**
- Finds issue with feature
- Edits help page to describe correct behavior
- Creates issue linking to proposed fix
- Developer uses corrected help text as spec

**Path 3: Feature Proposer**
- Writes help page for non-existent feature
- "Here's how X should work..."
- Community discusses feasibility
- If approved, help text becomes implementation spec

**Path 4: Developer**
- Reads help page (the spec)
- Uses it to generate boilerplate
- Implements in FlowCode
- Links code to help page
- Updates status metadata

### Implementation Roadmap

#### Phase 1: Foundation (v1.0) - 3-4 weeks

**Implement:**
- Deploy Forgejo server (self-hosted or cloud)
- Create flowcode-help repository structure
- Integrate WYSIWYG editor into IDE
- Git commit on every help edit
- Three-tier permission system
- Basic Mallard XML export
- Offline Yelp help viewer

**Tools needed:**
- Forgejo instance (Docker deployment)
- CKEditor/TinyMCE (web-based WYSIWYG)
- Python script for Mallard XML conversion
- GitPython library for IDE integration

#### Phase 2: Enhanced Collaboration (v1.5) - 2-3 months

**Add:**
- Real-time collaborative editing (Operational Transform)
- Inline comments and suggestions (Google Docs-style)
- Implementation status dashboard
- Direct links from help to code/flowcharts
- Improved search and cross-referencing
- Screenshot/screen-recording tools in IDE

#### Phase 3: Advanced Features (v2.0) - 6+ months

**Add:**
- Task assignment and tracking
- Project planning integration
- Community voting on proposals
- AI-assisted doc-to-code pipeline (one-click)
- Multi-language support
- Advanced analytics (popular pages, contribution metrics)

### Technical Considerations

#### Data Storage

**All content in Git:**
```
flowcode-help/
├── .git/                    # Full version history
├── main/                    # Published documentation
│   ├── user-guide/
│   │   ├── getting-started
│   │   ├── first-program
│   │   └── ...
│   ├── reference/
│   │   ├── process-blocks
│   │   ├── decision-blocks
│   │   └── ...
│   └── tutorials/
│       ├── recipe-app
│       └── trading-card-app
├── proposed/                # User-submitted changes
│   ├── edit-12345/
│   └── edit-12346/
└── meta/                    # Configuration, templates
    ├── templates/
    └── stylesheets/
```

**Benefits:**
- Distributed: anyone can clone entire help wiki
- Offline: local copy works without server
- Portable: standard Git, works with any hosting
- Atomic: each edit is a complete, revertible commit

#### Export Pipeline

```python
# Simplified export process
def export_help_to_mallard(help_page):
    # Parse YAML metadata
    metadata = parse_yaml_header(help_page)
    
    # Convert WYSIWYG content to Mallard XML
    html_content = help_page.body
    mallard_xml = html_to_mallard(html_content)
    
    # Add metadata as Mallard info block
    mallard_xml.add_info(
        title=metadata['title'],
        id=metadata['id'],
        keywords=metadata['keywords']
    )
    
    # Write to offline help directory
    output_path = f"help/C/{metadata['id']}.page"
    write_file(output_path, mallard_xml)
```

#### Security Considerations

**Anti-spam measures:**
- Email verification required for authentication
- Rate limiting on edits (max 10/hour for new users)
- Automatic flagging of large deletions
- Trusted users can rollback spam instantly
- IP bans for persistent abusers

**Content safety:**
- All edits reviewed before appearing in stable release
- Proposed changes visible but clearly marked
- Git history provides audit trail
- Community moderation (trusted users)

### Why This Architecture Works

**1. Leverages Proven Technology**
- Forgejo: mature, actively maintained, GPL-compatible
- Git: industry-standard version control
- WYSIWYG editors: well-understood, many options
- Mallard XML: GNOME standard, Yelp support

**2. Low Barrier to Entry**
- Wiki-like editing (familiar to many)
- No Git knowledge required initially
- WYSIWYG (no Markdown to learn)
- Free signup (no gatekeeping)

**3. Scales with Community**
- Git handles thousands of contributors (Linux kernel proof)
- Forgejo supports large projects
- Distributed architecture prevents bottlenecks
- Self-hosted (no vendor capacity limits)

**4. Philosophically Consistent**
- Docs-first development (help IS the spec)
- Visual tools (WYSIWYG not markup)
- Democratized (anyone can contribute)
- Open source (Forgejo, Git, everything visible)

**5. Future-Proof**
- Extensible metadata (add fields without breaking old files)
- Feature toggles (enable gradually)
- Standard formats (Git, YAML, XML)
- Modular architecture (swap components if needed)

### Success Metrics

**How we'll know it's working:**

**Quantitative:**
- Number of community help edits per month
- Percentage of features documented before implementation
- Time from feature request to documentation to code
- Help page views vs code repository commits (should correlate)

**Qualitative:**
- Contributors report "I learned by documenting"
- Users say "I fixed the docs and they fixed the code"
- Developers say "Help text was perfect spec, AI worked first try"
- New contributors need minimal onboarding

---

## 9. Licensing & Legal

### Primary License: GNU GPL v3

FlowCode is released under the **GNU General Public License version 3 or later (GPL-3.0-or-later)**.

**Why GPL v3:**
- **Copyleft protection**: Ensures FlowCode stays free forever
- **Patent grant**: Protects users from patent lawsuits
- **Anti-tivoization**: Prevents hardware lockdown
- **Network copyleft**: Covers web services (via AGPL compatibility)
- **Industry standard**: Used by Linux, GCC, GIMP, Inkscape

**What this means for users:**
- Free to use, modify, and distribute
- Must share modifications if distributing
- Cannot make proprietary versions
- Strong community protection

### Component Licenses

FlowCode incorporates code from:

| Component | License | GPL v3 Compatible? |
|-----------|---------|-------------------|
| Dia | GPL v2+ | ✅ Yes |
| Gnumeric | GPL v2 or GPL v3 | ✅ Yes |
| Cambalache | LGPL v2.1 | ✅ Yes (via LGPL exception) |
| MiniMind | Apache 2.0 | ✅ Yes |
| llama.cpp | MIT | ✅ Yes |

All components are compatible with GPL v3 for the combined work.

### AI Model Licensing

**Model Weights:**
- MiniMind: Apache 2.0 (permissive, no copyleft)
- Distributed with FlowCode under Apache 2.0
- Fine-tuned weights: Apache 2.0 (same as base model)

**Training Data:**
- Hand-created examples: GPL v3 (part of FlowCode)
- Public code samples: Only GPL-compatible licenses used
- No proprietary code in training data

**Inference Engine (llama.cpp):**
- MIT License (permissive)
- Can be included in GPL v3 project

### End-User Code Licensing

**CRITICAL DISTINCTION:**

**The FlowCode IDE is GPL v3** (the tool itself)

**Code GENERATED by FlowCode is NOT GPL v3** (user's output)

This is the same model as GCC, Bison, and other GPL'd compilers:
- The compiler is GPL
- Your compiled programs are yours to license however you want

**From GPL v3 FAQ:**
> "The output of a program is not, in general, covered by the copyright on the code of the program. So the license of the code does not apply to the output."

**What this means for users:**
- FlowCode generates Python code
- Users own that generated code
- Users can license it however they want (MIT, proprietary, GPL, public domain, etc.)
- A recipe app can be proprietary if desired
- A trading card exchange can be open source or closed

**Exception:** If user includes GPL'd libraries in their program, those libraries' licenses apply to the combined work (standard GPL behavior).

### Contributor License Agreement (CLA)

**NO CLA REQUIRED.**

FlowCode uses **Developer Certificate of Origin (DCO)** instead:
- Lighter weight than CLA
- Standard in Linux kernel and many projects
- Contributors certify they have the right to submit code
- No copyright assignment required
- Sign-off with: `git commit -s`

**DCO Sign-off:**
```
Signed-off-by: Alice Developer <alice@example.com>
```

Certifies you agree to: https://developercertificate.org/

### Trademark

**"FlowCode"** name and logo:
- Owned by the project (no individual ownership)
- Can be used to refer to the official project
- Derivatives must use different names to avoid confusion
- Follows Debian Free Software Guidelines for trademarks

### Patent Grant

**GPL v3 includes patent protection:**
- Contributors grant patent license for their contributions
- Cannot sue users for patent infringement
- Provides legal safety for all users

**AI Model Patents:**
- MiniMind: Apache 2.0 includes patent grant
- No patent concerns for using the model

### Export Controls

**Cryptography:**
- FlowCode may include cryptographic software (SSL/TLS for network features)
- Complies with US export regulations (publicly available, GPL'd)
- Users responsible for compliance in their jurisdictions

**AI Models:**
- No export restrictions on MiniMind or similar models
- Openly published research, not controlled technology

### Legal Disclaimer

```
FlowCode IDE - Visual Programming Environment
Copyright (C) 2025 FlowCode Contributors

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```

### Third-Party Code

**When incorporating code:**
- Must be GPL-compatible license
- Original copyright notices preserved
- License files included in `LICENSES/` directory
- Attribution in `CREDITS.md`

**SPDX License Identifiers:**
All source files include headers like:
```python
# SPDX-License-Identifier: GPL-3.0-or-later
# Copyright (C) 2025 Alice Developer <alice@example.com>
```

---

## Summary

**FlowCode is:**
- GPL v3 (free software, copyleft)
- Built on GPL-compatible components
- Generates code users can license freely
- Patent-protected via GPL v3
- Trademark-protected name
- Legally clean for worldwide use

**FlowCode is NOT:**
- Proprietary
- Locked to a single vendor
- Restricted by patents
- Contaminating user's code with GPL

**The GPL ensures FlowCode stays free for everyone, forever.**

---

## Appendix: Terminology

**Flowgrammer**: A person who develops software using FlowCode

**Tagline**: "Go with the flow" - emphasizing both the visual flow-based approach and the ease of use

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**License**: This document is licensed under CC BY-SA 4.0
