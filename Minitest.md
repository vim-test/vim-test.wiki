## Running individual tests

It's difficult to run individual tests with Minitest, because it doesn't accept line numbers (like RSpec), it only accepts regexes and test names. Test.vim, however, polyfills this feature by parsing the file to determine which test is the closest to your cursor, and constructs a regex.

All of the Minitest syntaxes are supported:

* Classic unit syntax

  ```rb
  class MathTest < Minitest::Test
    def test_addition
      assert_equal 2, 1 + 1
    end
  end
  ```
  ```sh
  # test.vim generates
  ruby -I test math_test.rb --name /MathTest#test_addition/
  ```

* Rails' unit syntax

  ```rb
  class MathTest < ActiveSupport::TestCase
    test "addition" do
      assert_equal 2, 1 + 1
    end
  end
  ```
  ```sh
  # test.vim generates:
  ruby -I test math_test.rb --name '/MathTest#test_addition/'
  ```

* Classic spec syntax

  ```rb
  describe "Math" do
    it "adds numbers" do
      (1 + 1).must_equal 2
    end
  end
  ```
  ```sh
  # test.vim generates:
  ruby -I test math_test.rb --name '/Math#test_\d+_adds numbers/'
  ```

* Explicit spec syntax

  ```rb
  class MathTest < Minitest::Spec
    it "adds numbers" do
      (1 + 1).must_equal 2
    end
  end
  ```
  ```sh
  # test.vim generates:
  ruby -I test math_test.rb --name '/MathTest#test_\d+_adds numbers/'
  ```

## Rake improvements

Whether or not you're using Rake for running your Minitest suite, Test.vim has you covered.

When using Rake, it's really difficult to pass test options. Luckily, test.vim has solved that problem for you. Just type in a normal `TestFile --seed 1234`, and test.vim will internally construct the proper command:

```
[bundle exec] rake test TEST="your_file_test.rb" TESTOPTS="--seed=1234"
```

## No Rake improvements

When not using Rake, it's really difficult to run the whole test suite. Test.vim has got your back here as well. If you type `:TestSuite`, test.vim will run:

```
[bundle exec] ruby -I test -e 'Dir["./test/**/*_test.rb"].each &method(:require)'
```