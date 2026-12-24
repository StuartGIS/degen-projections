Before every tournament:
1. Create a "draft_results" csv file after the draft.
2. Upload that csv to the folder for the current season (for example, `2027`).
3. Confirm it is the newest draft results file in that season folder so the live tables use it.
4. Update the text tournament description for the course, location, and dates.

After every tournament:
1. Download a csv of the Drafted Players Detailed Live-Tournament Scoring table, and add a tourney_num column and values
2. Upload that table to the current season folder
3. Download a csv of the Full Field Detailed Live-Tournament Scoring table.
4. Add a tourney_num column to that table and give it its correct number.
5. Upload those csv's to the current season folder.
6. Update the season standings descriptions x3
7. Update season earnings
8. Update season geography picks

At the end of a season, change `CURRENT_SEASON` in `streamlit_app.py` to the
new season, move the completed season's CSV files into its year folder, and
create a folder for the new year. The app keeps completed-season standings
under the archived year while the current season's standings appear first.


### How to run it on your own machine

1. Install the requirements

   ```
   $ pip install -r requirements.txt
   ```

2. Run the app

   ```
   $ streamlit run streamlit_app.py
   ```
