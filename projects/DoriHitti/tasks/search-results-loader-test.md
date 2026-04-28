# Search Results Loader Blueprint (Test)

## 🎯 Goal
Cleanup and optimize the "Load More" handler for search results.

## 🏗 Architecture Context
- webservices/SearchResultsLoadMore.ashx.vb
- Website/Controls/Components/SearchControl.ascx

## 📜 Instructions
1. **Search**: Analyze the pagination logic in the .ashx handler.
2. **Checkout**: Use 	f edit on the handler and the control.
3. **Logic**: Remove hardcoded page sizes and use the constant from the code-behind.
4. **HTML**: Ensure the BuildCardHtml matches the project's CSS classes.

## ✅ Verification
Verify the "X-Has-More" header is correctly returned in the AJAX response.
