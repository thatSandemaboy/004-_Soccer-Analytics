# Soccer Analytics - Pass Maps

A comprehensive soccer analytics project focusing on creating detailed pass maps for player and team analysis. This project uses Python and mplsoccer to visualize passing patterns and performance.

## 🚀 Features

- **Pass Map Visualization**: Create detailed pass maps showing successful and unsuccessful passes
- **StatsBomb Data Integration**: Compatible with StatsBomb data format
- **Professional Styling**: Dark-themed, publication-ready visualizations
- **Player Analysis**: Individual player passing performance analysis
- **Interactive Jupyter Notebooks**: Easy-to-use notebook interface for analysis

## 📋 Requirements

- Python 3.8+
- pandas
- matplotlib
- mplsoccer
- seaborn
- jupyter

## 🛠️ Installation

1. Clone the repository:
```bash
git clone https://github.com/thatSandemaboy/004-_Soccer-Analytics.git
cd 004-_Soccer-Analytics
```

2. Install the required packages:
```bash
pip install -r requirements.txt
```

## 📊 Usage

1. **Open the Jupyter Notebook**:
```bash
jupyter notebook "Pass map tutorial.ipynb"
```

2. **Run the cells** to generate pass maps from the provided data

3. **Customize the analysis** by modifying the parameters in the notebook

## 📁 Project Structure

```
004-_Soccer-Analytics/
├── Pass map tutorial.ipynb    # Main analysis notebook
├── messibetis.csv            # Sample data (Messi vs Real Betis)
├── requirements.txt          # Python dependencies
├── README.md                # Project documentation
└── .gitignore               # Git ignore rules
```

## 🎯 Data Format

The project expects CSV data with the following columns:
- `x`, `y`: Starting coordinates of the pass
- `endX`, `endY`: Ending coordinates of the pass
- `outcome`: 'Successful' or 'Unsuccessful'

## 📈 Example Output

The notebook generates professional pass maps with:
- ✅ Green lines and dots for successful passes
- ❌ Red lines and dots for unsuccessful passes
- 🏟️ Accurate soccer pitch representation using StatsBomb format
- 🎨 Dark theme for publication-ready visualizations

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Dependencies

- [mplsoccer](https://mplsoccer.readthedocs.io/) - Soccer field plotting library
- [pandas](https://pandas.pydata.org/) - Data manipulation and analysis
- [matplotlib](https://matplotlib.org/) - Plotting library
- [seaborn](https://seaborn.pydata.org/) - Statistical data visualization

## 🏆 Acknowledgments

- StatsBomb for the pitch coordinate system
- mplsoccer community for the excellent visualization tools
- Soccer analytics community for inspiration and best practices

## 📞 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Made with ⚽ for soccer analytics enthusiasts**
