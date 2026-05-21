# Soccer Pass Map Analytics

A Jupyter notebook project for creating soccer pass maps from event data using Python and `mplsoccer`.

The repo demonstrates a compact analytics workflow: load event data, filter passing actions, and render a pitch visualization that separates successful and unsuccessful passes.

## Why This Exists

Soccer event data becomes much easier to reason about when it is spatial. This notebook turns a raw passing table into a visual analysis surface for player/team movement, pass completion, and field tilt.

## Features

- **Pass map visualization**: successful and unsuccessful passes on a soccer pitch
- **StatsBomb-style data support**: compatible with event-coordinate formats
- **Player analysis**: isolate and inspect individual passing patterns
- **Notebook workflow**: easy to run and modify for a new match or player

## Requirements

- Python 3.8+
- pandas
- matplotlib
- mplsoccer
- seaborn
- jupyter

## Installation

1. Clone the repository:
```bash
git clone https://github.com/thatSandemaboy/004-_Soccer-Analytics.git
cd 004-_Soccer-Analytics
```

2. Install the required packages:
```bash
pip install -r requirements.txt
```

## Usage

1. **Open the Jupyter Notebook**:
```bash
jupyter notebook "Pass map tutorial.ipynb"
```

2. **Run the cells** to generate pass maps from the provided data

3. **Customize the analysis** by modifying the parameters in the notebook

## Project Structure

```
004-_Soccer-Analytics/
├── Pass map tutorial.ipynb    # Main analysis notebook
├── messibetis.csv            # Sample data (Messi vs Real Betis)
├── requirements.txt          # Python dependencies
├── README.md                # Project documentation
└── .gitignore               # Git ignore rules
```

## Data Format

The project expects CSV data with the following columns:
- `x`, `y`: Starting coordinates of the pass
- `endX`, `endY`: Ending coordinates of the pass
- `outcome`: 'Successful' or 'Unsuccessful'

## Example Output

The notebook generates pass maps with:

- green lines and dots for successful passes
- red lines and dots for unsuccessful passes
- soccer pitch coordinates using a StatsBomb-style format
- a dark visual theme suitable for reports or analysis notes

## Portfolio Note

This is best understood as a focused analytics notebook rather than a full application. A clearer public repo name would be `soccer-pass-map-analytics`.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Dependencies

- [mplsoccer](https://mplsoccer.readthedocs.io/) - Soccer field plotting library
- [pandas](https://pandas.pydata.org/) - Data manipulation and analysis
- [matplotlib](https://matplotlib.org/) - Plotting library
- [seaborn](https://seaborn.pydata.org/) - Statistical data visualization

## Acknowledgments

- StatsBomb for the pitch coordinate system
- mplsoccer community for the excellent visualization tools
- Soccer analytics community for inspiration and best practices

## Contact

For questions or suggestions, please open an issue on GitHub.

---

Made for soccer analytics exploration.
