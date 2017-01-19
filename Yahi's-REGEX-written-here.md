Welcome to the mealyzer wiki!


find . -mindepth 2 -type f -name '*.jpg' -exec bash -c 'mv "$1" "${1%/*}"/pic.jpg' - '{}' \;


