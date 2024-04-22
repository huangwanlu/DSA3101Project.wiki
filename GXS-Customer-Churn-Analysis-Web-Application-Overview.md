Welcome to our application! This platform is designed to help businesses understand customer churn—the rate at which customers leave a service or product—and to offer strategies to keep them engaged. Here's a summary of what this application can do and how you can use it.

# Dashboard
The dashboard is the main screen where you can access various charts and information about customer churn.

<img width="1440" alt="Screenshot 2024-04-23 at 1 08 41 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/156331932/00444906-20c8-42e7-81ab-9b0c36225711">

# Navigation
* Sidebar: This is a menu on the side of the screen. It includes the GXS Bank logo and links to different parts of the application, like "Churn Predictions" and "Retention Strategies." You can hide or show this sidebar to make more space on your screen.
* Topbar: This is a bar at the top of the screen where you can switch between dark mode and light mode, depending on your preference.

```
<Item
 title="Retention Stategies"
 to="/retention-strategies"
 icon={<OnlinePredictionIcon />}
 selected={selected}
 setSelected={setSelected}
 sx = {{ fontSize: '1rem' }}
 />
 <Item
 title="Churn Predictions"
 to="/churn-prediction"
 icon={<OnlinePredictionIcon />}
 selected={selected}
 setSelected={setSelected}
 sx = {{ fontSize: '1rem' }}
 />
```
Here is how we created the sidebar. The web application navigates to the "`/retention-strategies`" route or "`/churn-prediction`" route when clicked respectively.

# Charts and Visualizations
The dashboard includes several charts to help you understand customer churn:

* Overall Churn Rate: This shows the overall rate at which customers leave the bank.
* Pie Charts: These charts break down the churned customers by gender and activity level. This helps you see which groups are more likely to leave.
* Churn Drivers: This chart ranks the most significant reasons why customers leave.
* Bar Graph: This graph shows churn rates across different age groups, giving you a sense of which ages are more prone to churn.

# Retention Strategies
The "Retention Strategies" section provides ideas and recommendations to reduce customer churn. It includes a detailed list of the key factors contributing to churn and offers specific strategies to address each one. For example, the strategies might include special offers for loyal customers or personalized customer service.

# Churn Predictions
This section allows you to predict customer churn by uploading a CSV file (a type of spreadsheet file). Here's what you can do in this section:

<img width="1440" alt="Screenshot 2024-04-23 at 1 12 49 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/156331932/ce0756dd-de7c-4c3a-98ab-1affd8dd46b2">
<img width="1440" alt="Screenshot 2024-04-23 at 1 13 05 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/156331932/00e04188-c5bd-4e68-8dbd-27686a3666bf">

* File Upload: You can upload a CSV file containing customer data. A helpful question mark icon shows you what the file should look like, with details on the required columns and data format.
* Displaying Predictions: After uploading the file, you'll see a table with a new "Churn" column. If a customer is predicted to churn, it will show "1"; if not, it will show "0." This makes it easy to identify which customers are at risk.
* Sorting and Filtering: You can sort the data in ascending or descending order, or filter it by specific criteria. For example, you can filter by "Country" to see customers from a particular country.

```
const handleUploadClick = async (event) => {
        event.preventDefault();

        const formData = new FormData();
        formData.append('file_upload', file);

        try {
            const endpoint = "http://localhost:8000/uploadfile/"
            const response = await fetch(endpoint, {
                method: "POST",
                body: formData
            });
            const data = await response.json();
            setChurnData(data);
            setDataFetched(true);
            console.log(churnData)
    }
```

1. Prevent Default Behavior: The first thing this function does is prevent the default behavior of the event (usually a button click or form submission). This stops the browser from doing anything unexpected, like reloading the page.
2. Create `FormData`: The function creates a new FormData object, which is a special kind of data structure used to send files or form data over the internet.
3. Add the File: The `formData.append('file_upload', file)` line takes a file (from an uploads input field) and adds it to the `FormData` object. This step makes the file ready for sending to a server.
4. Send the File to a Server: The function tries to send the `FormData` to a specific address, "http://localhost:8000/uploadfile/". This address is where the file will be uploaded. The fetch function is used to make this request to the server, using the "POST" method, which is typically used for sending data.
5. Get the Response: After sending the file, the function waits for the server's response. If everything goes well, the server will send back some data. This step is where the file is uploaded, and the server processes it.
6. Set Churn Data: Once the server's response is received, the function takes the data and uses `setChurnData(data)` to update a state variable with the returned data. This data contain information related to the file that was uploaded, like churn predictions. 
7. Set Data Fetched: The function then sets `dataFetched` to true, indicating that the file upload was successful and data has been received. This can trigger other parts of the application to update or display the data uploaded with a new "Churn" column.


# Data Export
This feature allows you to download reports and export data. You can download reports from both the main dashboard and the "Churn Predictions" section. The "Download Report" button lets you export to a PDF, while the "Export to CSV" button creates a CSV file for sharing or further analysis. These features make it easier to share insights with others or keep a record of your analysis.

```
    const handleExport = () => {
        const csvData = churnData.map(row => 
            columns.map(column => `"${row[column.field] || ''}"`).join(',')
        );
        const csvContent = [
            columns.map(column => column.headerName).join(','), // header row
            ...csvData // data rows
        ].join('\n');

        const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
        const link = document.createElement('a');
        link.href = URL.createObjectURL(blob);
        link.setAttribute('download', 'churn_data.csv');
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    }
```

Here is how we allow users to export data from the application to a CSV file. 
1. Convert Data to CSV Format: The function starts by converting the existing `churnData` into CSV format. CSV is a common way to represent spreadsheet-like data, where each row is a line, and each column is separated by commas.
> * Map Data to CSV: The function takes each row of `churnData` and creates a string of data separated by commas. It does this by going through each column and extracting the value for that row. If there's no value, it uses an empty string.
2. Create the CSV Content: The `csvContent` variable holds the complete CSV content, including:
> * Header Row: The first row contains the column headers (the names of each data field).
> * Data Rows: The rest of the rows contain the actual data, one row for each record in `churnData`.
3. Create a Blob (Binary Large Object): The function creates a Blob using the `csvContent`. A Blob is a way to represent raw data that can be treated as a single object. This Blob has a type of `text/csv`, indicating it's a CSV file, with a character set of utf-8 to ensure proper text encoding.
4. Create a Download Link: The function creates a link (`<a>`) to allow downloading the Blob as a file:
> * Assign Blob to Link: It sets the href of the link to a URL created from the Blob. This makes the Blob accessible as a downloadable resource.
> * Set Download Attribute: The link's download attribute is set to '`churn_data.csv`', specifying the default name for the downloaded file.
5. Download the File: The function adds the link to the document's body, then simulates a click on the link. This action triggers the download of the CSV file.
> * Remove the Link: After the download is triggered, the function removes the link from the document's body to clean up.



