# Mutational Landscape Analysis

## Overview

Mutational Landscape Analysis is a revolutionary feature enabled by the extreme speed (<50ms per sequence) of our protein disorder classifier. By systematically mutating every position in a protein sequence and classifying each variant, we can map the complete **mutation-disorder phase space** - revealing where and how proteins are vulnerable to misfolding.

## What This Enables

### The Core Insight
Traditional protein analysis tools answer: *"What is the structure of this protein?"*

Mutational Landscape Analysis answers: *"How fragile is this protein to mutation? Where does it break? Which changes stabilize or destabilize it?"*

This is **not** structure prediction - it's **mutation sensitivity mapping** at a scale never before computationally feasible.

## Why This is Possible Now

### Performance Breakthrough
- **12,750 sequences/second** throughput in Python
- **100,000+ sequences/second** projected in Go (10x faster)
- **Complete single-point mutational scan** of a 500-residue protein in <1 second

### Mathematical Scale
For a protein of length N:
- **20 × N total single-point mutations** (20 amino acids per position)
- Example: 100-residue protein = 2,000 variants analyzed in **0.16 seconds**
- Example: 500-residue protein = 10,000 variants analyzed in **<1 second** (Go)

## Scientific Applications

### 1. Clinical Variant Interpretation
**Problem:** Patient has a novel missense mutation in a disease gene. Is it pathogenic?

**Solution:** Compute disorder propensity change. Mutations that push structured regions toward disorder are often pathogenic.

**Speed:** Answer in milliseconds, not hours or days.

### 2. Protein Engineering & Therapeutic Design
**Problem:** Need to stabilize a therapeutic protein or antibody for shelf life.

**Solution:** Scan all positions to find stabilizing mutations that reduce disorder propensity in critical regions.

**Scale:** Pre-screen 10,000+ candidates computationally before any wet-lab work.

### 3. Drug Resistance Prediction
**Problem:** Which mutations in a viral protein (HIV protease, SARS-CoV-2 spike) confer drug resistance?

**Solution:** Map mutations that alter local disorder - often correlated with binding site flexibility and resistance.

### 4. Directed Evolution & Mutagenesis Planning
**Problem:** Which positions should be targeted for random or saturation mutagenesis?

**Solution:** Identify "fragile positions" where mutations have large effects vs "robust positions" where sequence is tolerant.

### 5. Neurodegenerative Disease Research
**Problem:** Understanding how mutations in proteins like tau, α-synuclein, or prion protein lead to aggregation.

**Solution:** Map positions where mutations increase disorder propensity - often aggregation hotspots.

## Visualization Concepts

### 1. Mutation Sensitivity Heatmap
- **X-axis:** Position in sequence (1 to N)
- **Y-axis:** Amino acid substitution (20 possibilities)
- **Color:** Change in disorder probability (Δ disorder score)
- **Result:** Visual "fragility map" showing mutation-sensitive regions

### 2. Position-Specific Tolerance Score
- For each position, calculate variance across all 20 substitutions
- High variance = fragile position (mutations have big effects)
- Low variance = robust position (sequence tolerant to changes)

### 3. Critical Anchor Point Identification
- Positions where specific amino acids "anchor" the structure
- Mutations that flip disorder→folded or folded→disorder
- Identify key residues maintaining protein stability

## API Endpoints (Proposed)

### Phase 1: Core Functionality

#### 1. Single Mutation Scan
```
POST /api/v1/landscape/single-mutation
```
Mutate every position to every amino acid and return full landscape.

**Request:**
```json
{
  "sequence": "MKVLWAALLVTFLAGCQAKVEQAVETEPEPELRQTDENPVVHFFKNIVTPRTPPPSQGKVKVKVV",
  "options": {
    "include_wildtype": true,
    "format": "matrix"
  }
}
```

**Response:**
```json
{
  "sequence_length": 66,
  "wildtype_score": 0.23,
  "mutation_count": 1320,
  "execution_time_ms": 103,
  "results": {
    "position_1": {
      "wildtype": "M",
      "mutations": {
        "A": {"disorder_prob": 0.28, "delta": 0.05},
        "C": {"disorder_prob": 0.31, "delta": 0.08},
        ...
      }
    },
    ...
  }
}
```

#### 2. Fragility Map
```
POST /api/v1/landscape/fragility-map
```
Compute position-specific mutation sensitivity scores.

**Request:**
```json
{
  "sequence": "MKVLWAALLVTFLAGCQAKVEQAVETEPEPELRQTDENPVVHFFKNIVTPRTPPPSQGKVKVKVV",
  "metric": "variance"
}
```

**Response:**
```json
{
  "sequence_length": 66,
  "fragility_scores": [
    {"position": 1, "amino_acid": "M", "sensitivity": 0.12, "rank": 34},
    {"position": 2, "amino_acid": "K", "sensitivity": 0.45, "rank": 3},
    ...
  ],
  "critical_positions": [2, 15, 23, 47],
  "robust_positions": [1, 8, 19, 52]
}
```

#### 3. Variant Effect Prediction
```
POST /api/v1/landscape/variant-effect
```
Evaluate specific mutation(s) against wildtype.

**Request:**
```json
{
  "sequence": "MKVLWAALLVTFLAGCQAKVEQAVETEPEPELRQTDENPVVHFFKNIVTPRTPPPSQGKVKVKVV",
  "mutations": [
    {"position": 15, "wildtype": "A", "mutant": "V"},
    {"position": 23, "wildtype": "E", "mutant": "K"}
  ]
}
```

**Response:**
```json
{
  "wildtype_score": 0.23,
  "mutations": [
    {
      "mutation": "A15V",
      "wildtype_prob": 0.23,
      "mutant_prob": 0.31,
      "delta": 0.08,
      "effect": "destabilizing",
      "severity": "moderate"
    },
    {
      "mutation": "E23K",
      "wildtype_prob": 0.23,
      "mutant_prob": 0.19,
      "delta": -0.04,
      "effect": "stabilizing",
      "severity": "minor"
    }
  ],
  "combined_score": 0.27,
  "interpretation": "Net destabilizing effect"
}
```

### Phase 2: Advanced Analytics

#### 4. Batch Landscape Analysis
```
POST /api/v1/landscape/batch
```
Process multiple proteins in parallel for comparative analysis.

#### 5. Critical Region Identification
```
POST /api/v1/landscape/critical-regions
```
Identify contiguous regions that are highly sensitive to mutation.

#### 6. Stabilization Recommendations
```
POST /api/v1/landscape/optimize-stability
```
Suggest mutations that reduce disorder propensity (protein engineering).

### Phase 3: Visualization & Export

#### 7. Heatmap Export
```
GET /api/v1/landscape/{job_id}/heatmap
```
Export mutation landscape as PNG/SVG heatmap.

#### 8. CSV/JSON Export
```
GET /api/v1/landscape/{job_id}/export?format=csv
```
Export full mutation matrix for external analysis.

## Implementation Notes

### Go Port Priority
The Go implementation is critical for achieving 100,000+ seq/sec throughput, enabling:
- Real-time mutational scanning for web interfaces
- Full proteome-scale analysis
- Interactive exploration tools

### Caching Strategy
- Mutation results for identical sequences should be cached
- TTL-based cache invalidation
- Position-specific caching for partial rescans

### Rate Limiting Considerations
Even at 100K seq/sec, full scans are computationally intensive:
- 500-residue protein = 10,000 classifications
- Implement per-user limits on landscape analysis
- Consider async processing for large proteins (>1000 residues)

## Use Case Examples

### Example 1: Clinical Genetics
A patient presents with a novel missense mutation (p.G234D) in a structural protein. Run variant-effect analysis in milliseconds to assess pathogenicity before ordering expensive functional assays.

### Example 2: Antibody Engineering
Optimize a therapeutic antibody CDR region for stability. Run fragility-map analysis to identify positions that can be mutated without disrupting binding, then test stabilizing substitutions computationally before expression.

### Example 3: SARS-CoV-2 Spike Analysis
Map the mutational landscape of spike protein RBD. Identify which positions, when mutated, increase local disorder - potential indicators of immune escape or altered ACE2 binding.

## Future Directions

### Multi-point Mutations
Extend beyond single-point mutations to double/triple mutants (combinatorially expensive but valuable).

### Integration with AlphaFold
Combine structure predictions with disorder landscape - where do disordered regions appear in 3D models?

### Machine Learning Integration
Train models to predict functional impact based on disorder landscape fingerprints.

---

## Getting Started

For implementation, Copilot agents should:
1. Start with Phase 1 endpoints (core functionality)
2. Implement efficient Go classifier first
3. Add caching layer for performance
4. Build async job queue for large analyses
5. Create visualization endpoints

**Target Performance:** <2 seconds for complete single-mutation scan of 200-residue protein