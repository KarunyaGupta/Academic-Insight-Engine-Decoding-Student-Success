# Academic Insight Engine: Decoding Student Success 🎓📊

A comprehensive data analysis project that explores the relationship between various academic factors and student performance through exploratory data analysis (EDA), visualizations, and insights generation.

## 📋 Table of Contents
- [Overview](#overview)
- [Dataset Description](#dataset-description)
- [Project Structure](#project-structure)
- [Features](#features)
- [Requirements](#requirements)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Analysis Components](#analysis-components)
- [Key Insights](#key-insights)
- [Visualizations](#visualizations)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project analyzes student academic performance data to understand how various factors influence final exam outcomes. The analysis focuses on:

- **Study Hours**: Time spent studying per week
- **Sleep Duration**: Average hours of sleep per night
- **Attendance**: Class attendance percentage
- **Prior Academic Performance**: Previous exam scores
- **Final Exam Scores**: Target variable for analysis

The goal is to identify patterns and correlations that can help educators and students optimize learning strategies for better academic outcomes.

## 📊 Dataset Description

### Input Data
**File**: `student_exam_scores.csv`

The dataset contains **201 student records** with the following features:

| Column Name | Data Type | Description | Range/Values |
|-------------|-----------|-------------|--------------|
| `student_id` | String | Unique identifier for each student | S001 - S201 |
| `hours_studied` | Float | Weekly study hours | 1.3 - 10.8 hours |
| `sleep_hours` | Float | Average nightly sleep duration | 4.3 - 8.8 hours |
| `attendance_percent` | Float | Class attendance percentage | 54.2% - 95.1% |
| `previous_scores` | Integer | Previous exam scores | 45 - 88 points |
| `exam_score` | Float | Final exam score (target variable) | 18.3 - 40.3 points |

### Data Quality
- ✅ **No missing values**: Complete dataset with no null entries
- ✅ **No duplicates**: All records are unique
- ✅ **Clean data**: Ready for analysis without preprocessing

## 📁 Project Structure

```
Academic-Insight-Engine-Decoding-Student-Success/
│
├── analyzing-student-academic-performance.ipynb    # Main analysis notebook
├── student_exam_scores.csv                        # Input dataset
├── README.md                                      # Project documentation
└── outputs/                                       # Generated visualizations (created during analysis)
    ├── correlation_heatmap.png
    ├── sleep_distribution.png
    ├── study_hours_distribution.png
    ├── previous_vs_exam_scores.png
    ├── exam_score_histogram.png
    └── sleep_vs_exam_boxplot.png
```

## ✨ Features

### 🔍 Exploratory Data Analysis (EDA)
- **Data Overview**: Shape, structure, and basic statistics
- **Data Quality Assessment**: Null values, duplicates, and unique value analysis
- **Statistical Summary**: Descriptive statistics for all numerical features

### 📈 Visualization Suite
- **Distribution Analysis**: Study hours and sleep patterns
- **Correlation Analysis**: Heatmap showing relationships between variables
- **Scatter Plots**: Previous scores vs. exam performance
- **Box Plots**: Sleep hours impact on exam scores
- **Histograms**: Final exam score distribution
- **Pair Plots**: Comprehensive feature relationships

### 🧮 Statistical Analysis
- **Correlation Matrix**: Quantified relationships between variables
- **Performance Patterns**: Identification of key success factors
- **Data Insights**: Actionable findings for academic improvement

## 🛠 Requirements

### Python Libraries
```python
numpy>=1.21.0
pandas>=1.3.0
matplotlib>=3.4.0
seaborn>=0.11.0
warnings (built-in)
```

### System Requirements
- **Python**: 3.7 or higher
- **Memory**: Minimum 2GB RAM
- **Storage**: 50MB free space for outputs

## 🚀 Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/KarunyaGupta/Academic-Insight-Engine-Decoding-Student-Success.git
   cd Academic-Insight-Engine-Decoding-Student-Success
   ```

2. **Install required packages**:
   ```bash
   pip install numpy pandas matplotlib seaborn
   ```

3. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook analyzing-student-academic-performance.ipynb
   ```

## 📝 Usage

### Running the Analysis
1. Open the Jupyter notebook `analyzing-student-academic-performance.ipynb`
2. Execute cells sequentially from top to bottom
3. View generated visualizations and insights
4. Modify parameters or add custom analysis as needed

### Expected Outputs
The analysis generates:
- **Statistical summaries** of student performance data
- **Interactive visualizations** showing relationships between variables
- **Correlation insights** highlighting key performance factors
- **Distribution plots** revealing data patterns

## 🔬 Analysis Components

### 1. Data Exploration
- Dataset structure and dimensions
- Feature data types and ranges
- Missing value assessment
- Duplicate detection

### 2. Statistical Analysis
- Descriptive statistics for all features
- Correlation matrix computation
- Unique value analysis per feature

### 3. Visualization Analysis
- **Sleep Hours Distribution**: Understanding sleep patterns across students
- **Study Hours Distribution**: Analyzing study time allocation
- **Correlation Heatmap**: Visualizing relationships between all variables
- **Scatter Analysis**: Previous scores vs. final exam performance
- **Box Plot Analysis**: Sleep duration impact on exam scores
- **Histogram Analysis**: Final exam score distribution patterns
- **Pair Plot Matrix**: Comprehensive variable relationships

## 💡 Key Insights

Based on the analysis, the project reveals:

### 📊 Performance Correlations
- Relationship strength between study habits and exam performance
- Impact of sleep quality on academic outcomes
- Attendance patterns and their effect on final scores
- Previous academic performance as a predictor

### 🎯 Success Factors
- Optimal study hour ranges for maximum performance
- Ideal sleep duration for academic success
- Attendance thresholds for good performance
- Consistency patterns in high-performing students

### 📈 Data Patterns
- Distribution characteristics of exam scores
- Outlier identification in student performance
- Clustering patterns in student behavior
- Performance range analysis

## 📸 Visualizations

The project generates comprehensive visualizations including:

1. **Distribution Plots**: Understanding data spread and patterns
2. **Correlation Heatmap**: Color-coded relationship matrix
3. **Scatter Plots**: Point-by-point relationship analysis
4. **Box Plots**: Quartile-based performance analysis
5. **Histograms**: Frequency distribution visualization
6. **Pair Plots**: Multi-dimensional relationship exploration

## 🎓 Educational Value

This project serves as an excellent learning resource for:
- **Data Science Students**: Practical EDA techniques
- **Educators**: Understanding factors affecting student performance
- **Academic Researchers**: Baseline analysis for educational studies
- **Students**: Self-assessment and improvement strategies

## 🤝 Contributing

Contributions are welcome! Please feel free to:
- Report bugs or issues
- Suggest new analysis techniques
- Add additional visualizations
- Improve documentation
- Enhance data preprocessing methods

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Karunya Gupta**
- GitHub: [@KarunyaGupta](https://github.com/KarunyaGupta)

## 🙏 Acknowledgments

- Thanks to the open-source community for providing excellent data analysis libraries
- Educational institutions for inspiring data-driven academic insights
- Contributors who help improve this project

---

⭐ **If you found this project helpful, please consider giving it a star!** ⭐

*Last updated: October 2025*