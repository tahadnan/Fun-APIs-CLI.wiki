# Fun-APIs-CLI Wiki

## Acquiring the API Key:
1. Go to [Ninjas API](https://www.api-ninjas.com) website.
2. Sign up and get your API key 
## Setting up the API Key

There are two methods to set up the API key:

### Method 1: Using a Configuration File

1. Navigate to the `API_handling/` directory.
2. Create a `config.json` file.
3. Add the following content to the file:

```json
{
    "api_key": "<your-ninjas-api-key>"
}
```

**Note:** Replace `<your-ninjas-api-key>` with your actual API key.

### Method 2: Using the script

+ Using the CLI:
    ```bash
    python3 fun_apis.py -c
    ```
+ Using the interactive mode:
    1. Run the interactive mode:
        ```bash
        python3 fun_apis.py -i 
        # Or
        python3 fun_apis.py --interactive
        ``` 
    2. Use the ```configure``` option aka ```2``` and you will be prompted to input your ninjas API key.