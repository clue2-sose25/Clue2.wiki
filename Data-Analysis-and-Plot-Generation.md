# CLUE2 Data Analysis and Automatic Plot Generation System

## Overview

CLUE2 includes a comprehensive automated data analysis and visualization system that processes experiment results and generates interactive plots, statistical analyses, and comparative visualizations. The system consists of two main components: the `ExperimentResults` class for data loading and preprocessing, and the `DataAnalysis` class for visualization and statistical analysis.

## System Architecture

### Core Components

**ExperimentResults Class**
- Automated data loading from experiment measurements
- Data preprocessing and outlier detection
- Energy consumption calculations and aggregations
- Statistical data preparation and time-series alignment

**DataAnalysis Class**
- Interactive web dashboard generation (accessible at `http://localhost:8050`)
- Multiple visualization types with real-time filtering
- Statistical analysis including regression modeling
- Comparative analysis across experiment variants

**Technology Stack**
- **Visualization**: Matplotlib, Seaborn, Plotly with interactive Dash dashboards
- **Data Processing**: Pandas, NumPy for data manipulation and analysis
- **Statistical Analysis**: Scikit-learn, SciPy, Statsmodels for advanced analytics
- **Machine Learning**: Linear/Ridge/Lasso regression, Random Forest modeling

## Data Loading and Preprocessing

### Automated Data Collection

The system automatically discovers and loads measurement data from experiment directories, processing multiple data types:

**Pod-level Measurements**
- CPU, memory, and network usage metrics
- Energy consumption data from Kepler and Scaphandre
- Container-specific resource utilization
- Pod scaling behavior and lifecycle events

**Node-level Measurements**
- System-wide energy consumption
- Hardware utilization metrics
- Node capacity and allocation data

**Load Testing Statistics**
- Request/response metrics and latency percentiles
- Failure rates and reliability measurements
- Time-series performance data
- User load progression and scaling patterns

### Data Quality and Preprocessing

**Outlier Detection and Removal**
- Z-score based outlier detection (configurable threshold)
- Per-metric outlier analysis for CPU, memory, network, and energy data
- Automatic data cleaning with detailed logging of removed outliers

**Time Alignment and Synchronization**
- Automatic timestamp normalization across measurement sources
- Run-time calculation relative to experiment start
- Cross-correlation of metrics from different measurement systems

**Data Aggregation and Grouping**
- Configurable aggregation functions (mean, sum, min, max)
- Multi-level grouping by experiment variants, workloads, and iterations
- Statistical summary generation for boxplots and distribution analysis

## Interactive Dashboard Features

### Real-time Visualization Interface

**Multi-type Plot Generation**
- Scatter plots for correlation analysis with automatic trend detection
- Box plots with statistical summaries and mean indicators
- Line charts for time-series analysis and multi-variant comparison
- Histograms for distribution analysis with overlay capabilities
- Bar charts for categorical comparisons with grouping options
- Heatmaps for correlation matrices and statistical relationships

**Dynamic Filtering and Grouping**
- Real-time data filtering by experiment variants and workloads
- Custom column-based filtering with multiple criteria
- Grouping by instance, pod name, variant, workload, or run iteration
- Interactive axis selection from