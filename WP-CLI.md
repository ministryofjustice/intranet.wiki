# Locating a document by URL

Occasionally, a request will come in to identify the edit URL for a document base on it's download URL.

The following steps can help identify the document ID and edit screen URL.

1. Shell into an intranet pod
2. Run a database search e.g. `wp db search 2024/03/the-document-name.docx`
3. It should return a result that indicates the ID. 
    ```bash
    wp_posts:guid
    12345:tps://intranet.justice.gov.uk/documents/2024/03/the-document-name.docx
    ```
4. Confirm that the id is a document post type. `wp get post 12345`
5. Build the edit screen URL with the pattern `... wp-admin/post.php?post=12345&action=edit`