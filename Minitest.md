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

* Rails' unit syntax

  ```rb
  class MathTest < ActiveSupport::TestCase
    test "addition" do
      assert_equal 2, 1 + 1
    end
  end
  ```

* Classic spec syntax

  ```rb
  describe "Math" do
    it "adds numbers" do
      (1 + 1).must_equal 2
    end
  end
  ```

* Explicit spec syntax

  ```rb
  class MathTest < Minitest::Spec
    it "adds numbers" do
      (1 + 1).must_equal 2
    end
  end
  ```