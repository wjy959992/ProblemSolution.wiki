## Issue description
When build a teams agent use Microsoft 365 Agent Toolkit with python language.  
Follow issue happened.  
发生异常: SSLError
HTTPSConnectionPool(host='openaipublic.blob.core.windows.net', port=443): Max retries exceeded with url: /encodings/cl100k_base.tiktoken (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1007)')))
ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1007)

During handling of the above exception, another exception occurred:

urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='openaipublic.blob.core.windows.net', port=443): Max retries exceeded with url: /encodings/cl100k_base.tiktoken (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1007)')))

During handling of the above exception, another exception occurred:

  File "/Users/jiyun.wang/Documents/RM/WorkStation/PythonProject/TestAzureAIandAzureSearch/src/bot.py", line 52, in <module>
    ActionPlannerOptions(model=model, prompts=prompts, default_prompt="chat")
  File "/Users/jiyun.wang/Documents/RM/WorkStation/PythonProject/TestAzureAIandAzureSearch/src/app.py", line 11, in <module>
    from bot import bot_app
requests.exceptions.SSLError: HTTPSConnectionPool(host='openaipublic.blob.core.windows.net', port=443): Max retries exceeded with url: /encodings/cl100k_base.tiktoken (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1007)')))

## Solution
**Reference**:
https://stackoverflow.com/questions/76106366/how-to-use-tiktoken-in-offline-mode-computer  
**Cache download link**:
https://openaipublic.blob.core.windows.net/encodings/cl100k_base.tiktoken   
The basic logic is to download the cache to the local device to prevent SSLError.
But in fact, the network is available. Now, It's not known why this kind of issue happened.
The difficulty lies in finding the encoding code and rewriting it.
Then will show where is the encoding part.   
Need find out the python environment and go to the "teams" package.
For example:  
../.pyenv/versions/AAI_AS_py31016/lib/python3.10/site-packages/teams/ai/tokenizers
1. Download the "cl100k_base.tiktoken" to here and rename to 9b5ad71b2ce5302211f9c61530b329a4922fc6a4.
2. Rewrite the encoding code
There have one python file named '**gpt_tokenizer.py**'
Go to it, and put the code in the class structure.  
```
from __future__ import annotations
from typing import List
from tiktoken import Encoding, get_encoding
from .tokenizer import Tokenizer
import os

class GPTTokenizer(Tokenizer):
    """Used to encode and decode text for GPT-3.5/GPT-4 model."""
    _encoding: Encoding

    # Rewrite it for executing the local cache
    # tiktoken_cache_dir = '/Users/jiyun.wang/.pyenv/versions/AAI_AS_py31016/lib/python3.10/site-packages/teams/ai/tokenizers
    tiktoken_cache_dir = os.path.dirname(os.path.abspath(__file__))
    os.environ["TIKTOKEN_CACHE_DIR"] = tiktoken_cache_dir
    # validate
    assert os.path.exists(os.path.join(tiktoken_cache_dir,"9b5ad71b2ce5302211f9c61530b329a4922fc6a4"))

    def __init__(self):
        """Initializes the GPTTokenizer object."""
        self._encoding = get_encoding("cl100k_base")

    def decode(self, tokens: List[int]) -> str:
        """Decodes a list of tokens into a string.

        Args:
            tokens (List[int]): The list of tokens to be decoded.

        Returns:
            str: The decoded string.
        """
        return self._encoding.decode(tokens)

    def encode(self, text: str) -> List[int]:
        """Encodes a string into a list of tokens.

        Args:
            text (str): The string to be encoded.

        Returns:
            List[int]: The list of encoded tokens.
        """
        return self._encoding.encode(text)
```
Save. Resolved.

If anyone has a better solution please let me know.
Thank you.