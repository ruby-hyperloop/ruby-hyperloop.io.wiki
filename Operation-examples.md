```ruby
# Use case: we have a list of books and want to add one to the users basket

module Components
  module Books
    class List < React::Component::Base

      render(DIV) do
        Book.all.each do |book|
          li { "Add #{book.name}" }.on(:click) do
            AddBookToBasket(book: book) do |outcome|
              alert "Failed to add the book" unless outcome.success?
            end
          end
        end
      end
    end
  end
end

module Operations
  module Books
    class AddBookToBasket < HyperLoop::Operation::Base

      param :book, type: Book
      allow_operation { acting_user }

      execute do
        unless acting_user.basket.include? book
          acting_user.basket << book
          acting_user.save
        end
        unless book.interested_users.include? acting_user
          book.interested_users << acting_user
          book.save
          EmailUserAboutBook(book: params.book, user: acting_user)
          # would it be better to make this whole execute block server only?
          # guess that is my choice - new Operation or make this execute server only
        end
      end
    end

    class EmailUserAboutBook < HyperLoop::Operation::Base

      param :book, type: Book
      param :user, type: User
      allow_operation { acting_user }

      execute(:server) do
        # client code knows nothing about UserMailer...
        UserMailer.book_email(params.user, params.book)
      end

    end

  end
end

```