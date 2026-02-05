# 🌟 Sol Sprites

<div align="center">

**A collection of 333 unique elemental spirit NFTs on Solana**

*Cute chibi-style floating sprites representing the fundamental elements of nature*

<!-- [![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) -->
[![Solidity](https://img.shields.io/badge/Solidity-^0.8.20-363636?logo=solidity)](https://soliditylang.org/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)

</div>

---

## 📖 Overview

**Sol Sprites** is an NFT collection featuring 333 unique elemental spirit creatures, each representing different manifestations of nature's fundamental forces. Built as a combination of generative artwork and smart contract technology, this project showcases the intersection of art, blockchain, and creative automation.

Each sprite is a carefully crafted chibi-style character with:  
- **Flat 2D illustration** with matte colors and minimal gradients
- **Bold, clean outlines** with consistent thickness
- **Large glossy eyes** and expressive features
- **Elemental-themed color palettes** and glowing auras
- **Centered composition** optimized for profile pictures (PFPs)

---

## 🎨 Art Style & Philosophy

### Design Principles

The Sol Sprites collection adheres to a **strict style lock** to ensure visual consistency across all 333 pieces:  

```
✓ Flat 2D illustration, matte finish
✓ Minimal gradients (max 2 tones per color)
✓ Bold, clean outlines with consistent thickness
✓ Simple solid shapes with soft aura halos
✓ No shiny surfaces or specular highlights
✓ No 3D lighting, depth rendering, or cinematic effects
✓ No fog, smoke, particles, or atmospheric effects
```

### Visual Characteristics

Each sprite features:
- **Rounded chibi-style head** with flame-like or elemental top
- **Tiny floating body** giving a spirit-like appearance
- **Large glossy eyes** in various colors matching the element
- **Forehead symbols** (optional) - small, flat, minimal glyphs
- **Tight aura halo** surrounding the body (no fog or particles)
- **Flat pastel backgrounds** with single-color or subtle gradients

---

## 🗂️ Collection Structure

The collection is organized into **7 primary elemental categories** plus exclusive **1-of-1 pieces**:

```
sol-sprites_final/
├── 00 fire/              # Fire element sprites
├── 01 air/               # Air and wind element sprites
├── 02 earth/             # Earth and nature element sprites
│   ├── cannabis/         # Plant-based variants
│   ├── mushrooms/        # Fungal variants
│   └── plants/           # Flora variants
├── 03 electric/          # Electric and lightning sprites
│   └── diverged art/     # Experimental electric variants
├── 04 light/             # Light and radiant sprites
├── 05 shadow/            # Shadow and dark element sprites
│   └── derived artwork/  # Shadow variations
├── 06 water/             # Water, ice, and frost sprites
└── 07 1-of-1's/          # Exclusive unique pieces
    ├── earth/
    ├── fire/
    ├── magical/
    ├── surreal drugs earth/
    └── water/
```

### Element Categories

| Element | Description | Color Palette |
|---------|-------------|---------------|
| 🔥 **Fire** | Warm, energetic sprites with ember and flame themes | Reds, oranges, yellows, molten lava |
| 💨 **Air** | Light, flowing sprites representing wind and sky | Whites, light blues, soft pastels |
| 🌍 **Earth** | Grounded sprites with plant, stone, and nature themes | Greens, browns, earthy tones |
| ⚡ **Electric** | High-energy sprites with lightning and plasma | Bright yellows, electric blues, neon |
| ☀️ **Light** | Radiant sprites representing purity and illumination | Golds, whites, bright yellows |
| 🌑 **Shadow** | Mysterious sprites embodying darkness and void | Purples, deep blues, blacks |
| 💧 **Water** | Fluid sprites representing water, ice, and mist | Blues, teals, icy whites |
| ✨ **1-of-1's** | Exclusive unique pieces with special themes | Varied, unique palettes |

---

## 🛠️ Technical Components

### Smart Contract

The collection is powered by a Solidity smart contract built on ERC-721 standards:

**Key Features:**
- **Max Supply:** 333 sprites
- **Token Standard:** ERC-721 with URI Storage
- **Base Contract:** OpenZeppelin ERC721URIStorage + Ownable
- **Metadata:** Individual token URIs with contract-level metadata
- **Minting:** Owner-controlled minting with supply cap

```solidity
contract SolSprites is ERC721URIStorage, Ownable {
    uint256 public constant MAX_SUPPLY = 333;
    // ... mint function, URI management, etc.
}
```

> **Note:** The smart contract file currently shows MAX_SUPPLY = 600, but this will be updated to 333 for deployment. 

📄 [View full contract](./SolSprites.sol)

---

### Generation System

#### Master Prompt Template

The collection uses a templated prompt system for consistent art generation:

```
Simple, cute PFP of a small [ELEMENT NAME] spirit creature for an NFT collection —
a chibi-style floating sprite with a big rounded head, tiny body, and a simple 
flame-like top matching the proportions of the original fire sprite. 

Large glossy [EYE COLOR] eyes.  
Body color in [MAIN COLOR PALETTE]. 

A small, flat [SYMBOL NAME OR NONE] symbol on the forehead,
graphic and minimal, softly glowing but NOT a light source.  

STRICT STYLE LOCK: flat 2D illustration, matte finish...  
```

📄 [View master prompt](./master-prompt.txt)  
📄 [View example](./example-master-prompt.txt)

---

### Color Rebalancing Tool

A Python script for hue-shifting and color manipulation of sprites:

```python
# recolor.py - Hue shift utility for sprite variants
hue_shift_png(input_path, output_path, hue_shift_deg=180)
```

**Features:**
- HSV-based color transformation
- Saturation and value multipliers
- Outline preservation (low-saturation pixel protection)
- PNG with alpha channel support

📄 [View recolor script](./recolor.py)

---

## 🎯 Rarity System

The collection uses a tiered rarity structure across 333 total sprites:

| Tier | Count | Percentage | Examples |
|------|-------|------------|----------|
| **Common** | ~200 | 60% | Ember Fire, Pure Water, Breeze Spirit |
| **Uncommon** | ~100 | 30% | Solar Flame, Frost Ice, Storm Gust |
| **Rare** | ~25 | 7. 5% | Inferno, Glacier Spirit, Thunder Pulse |
| **Ultra Rare** | ~6 | 1.8% | Galaxy Mist, Crystal Prism, Aurora Spirit |
| **Mythic** | 2 | 0.6% | Quantum Glow, Cosmic Energy |

Additional traits affecting rarity:
- **Crystal Forehead:** Yes/No (50% distribution)
- **Element Type:** 64+ unique elemental variants
- **Background Color:** Matched to element theme

---

## ��� Repository Contents

| File/Folder | Description |
|-------------|-------------|
| `SolSprites.sol` | Main ERC-721 smart contract |
| `master-prompt.txt` | Template for generating sprites |
| `example-master-prompt.txt` | Filled example of generation prompt |
| `master. txt` | Full element list and trait system documentation |
| `style-lock.txt` | Strict style guidelines for consistency |
| `recolor.py` | Python utility for hue-shifting sprites |
| `sol-sprites_final/` | Final artwork organized by element |
| `metadata/` | JSON metadata for NFT tokens |
| `images/` | Additional artwork and references |
| `genesis reference images/` | Original reference sprites |
| `diverged artwork/` | Experimental and variant pieces |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v16+)
- **Python** (v3.8+) for color tools
- **Solidity** (0.8.20+) for smart contract deployment
- **OpenZeppelin Contracts** (v4.x+)

### Installation

```bash
# Clone the repository
git clone https://github.com/ryanshatch/sol-sprites. git
cd sol-sprites

# Install dependencies (if deploying contract)
npm install @openzeppelin/contracts
```

### Using the Color Tool

```bash
# Install Python dependencies
pip install pillow numpy

# Run color transformation
python recolor.py
```

Edit the script to customize:  
- `hue_shift_deg`: Degrees to shift hue (0-360)
- `sat_mult`: Saturation multiplier
- `val_mult`: Value/brightness multiplier

---

## 🎨 Generating New Sprites

1. **Choose an element** from the [master element list](./master.txt)
2. **Customize the prompt** using `master-prompt.txt` as a template
3. **Fill in parameters:**
   - `[ELEMENT NAME]`: e.g., "fire", "water", "shadow"
   - `[EYE COLOR]`: e.g., "yellow", "blue", "purple"
   - `[MAIN COLOR PALETTE]`: e.g., "molten lava", "icy blue"
   - `[SYMBOL NAME OR NONE]`: e.g., "Jupiter", "star", or leave blank
   - `[BACKGROUND COLOR]`: e.g., "black", "soft purple"

4. **Generate artwork** using your AI art tool of choice
5. **Apply style lock** - verify the output matches the strict guidelines
6. **(Optional)** Use `recolor.py` to create color variants

---

## 📜 Metadata Structure

Each NFT includes standardized metadata:

```json
{
  "name": "Sol Sprite #123",
  "description": "A unique elemental spirit from the Sol Sprites collection",
  "image": "ipfs://QmXXXXXXXXXXXXXXXXXXXXX",
  "attributes": [
    { "trait_type": "Element", "value": "Fire" },
    { "trait_type": "Variant", "value": "Ember Fire" },
    { "trait_type": "Crystal", "value": "Yes" },
    { "trait_type": "Rarity", "value": "Common" }
  ]
}
```

---

## 🔧 Smart Contract Deployment

### Deploy to Ethereum/Polygon/etc.

```javascript
// Example deployment script
const SolSprites = await ethers.getContractFactory("SolSprites");
const sprites = await SolSprites.deploy(
  "ipfs://QmBaseURI/",           // Base token URI
  "ipfs://QmContractMetadata"    // Contract metadata URI
);
await sprites.deployed();
```

### Minting

```javascript
// Mint a new sprite (owner only)
await sprites.mint(
  recipientAddress,
  "ipfs://QmTokenMetadata"
);
```

---

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is Copyriwriten by imaclone.x, you can refer to the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **OpenZeppelin** for secure smart contract templates
- **Pillow & NumPy** for image processing capabilities
- Community feedback and support

---

## 📧 Contact

**Ryan Hatch** - [@ryanshatch](https://github.com/ryanshatch)
**imaclone.x** - [@0ximaclone](https://imacl.one)

**Project Link:** [https://github.com/ryanshatch/sol-sprites](https://github.com/ryanshatch/sol-sprites)

---

<div align="center">

**Made with ❤️ for the NFT community**

*Collect them all, summon the elements* ✨

</div>
