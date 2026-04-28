# Master Prompt: DoriHitti Search Autocomplete & Results Cleanup

**Goal:** Perform a complete architectural cleanup of the Search Autocomplete and Search Results components to remove redundant logic and ensure full functionality.

**Instructions for the AI:**
1. **Deep Search Phase**: Do not rely on memory. Search the following paths:
   - Website/Controls/Master/SearchAutoComplete.ascx
   - webservices/SearchAutoComplete.ashx.vb
   - Website/Controls/Components/SearchControl.ascx & .vb
   - JS/PagesJS/site.js
2. **Environment Setup**:
   - Verify TFS login.
   - Always check out files using: & "C:\Program Files\Microsoft Visual Studio\2022\Enterprise\Common7\IDE\CommonExtensions\Microsoft\TeamFoundation\Team Explorer\TF.exe" edit "PATH" /prompt
3. **Technical Steps**:
   - Clean up SearchAutoComplete.ashx.vb: Remove unused request parameters and simplify HTML generation.
   - Standardize search term extraction in SearchControl.ascx.vb.
   - Protect all designer/project files.
4. **Accuracy**: Prioritize search-based verification over speed.
