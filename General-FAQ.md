### Why does the UPRT not detect the EICAR test file?
The Unwanted Program Removal Tool does not detect [the EICAR test file](https://en.wikipedia.org/wiki/EICAR_test_file) intentionally. ([VirusTotal scan of the file](https://www.virustotal.com/gui/file/131f95c51cc819465fa1797f6ccacf9d494aaaff46fa3eac73ae63ffbdfd8267/detection))<br>
This is because I (iam-py-test) do not want to spend unnecessary time adding fake signatures for every test file. <br>
The UPRT does have test files, which are listed below:<br>
Adware test file: https://github.com/iam-py-test/unwanted-program-removal-tool/blob/main/test_files/adware.txt<br>
PUP test file: https://github.com/iam-py-test/unwanted-program-removal-tool/blob/main/test_files/pup.txt<br>
Cryptominer (harmful) test file: https://github.com/iam-py-test/unwanted-program-removal-tool/blob/main/test_files/cryptominer.txt<br>
Trojan test file: https://github.com/iam-py-test/unwanted-program-removal-tool/blob/main/test_files/trojan.txt<br>
Ransomware test file: https://github.com/iam-py-test/unwanted-program-removal-tool/blob/main/test_files/ransomware.txt