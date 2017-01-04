(incomplete wip)

## This is a real life example taken from my Squaddie application. 

The Squad::Admin component renders a table with one line per squad and there are buttons for Editing, Deleting or creating new Squads. Edit or New open a Dialog over the Table. In this code all reading is done via ReactiveRecord and all writing is done via POST or PUT API calls to the backend.

I choose this example as it perfectly illustrates the mess of UI, Models and business logic distributed throughout the front end and (post API) Trailblazer Operation code. 

First I will paste all the code as it is today then refactor it as it will be so we can nicely compare.

Here is the module with the one big Admin component: (yes, I know its a huge component)

```ruby
module Components
  module Squad

    class Admin < React::Component::Base

      # following added to remove warning messages
      param :route
      param :history
      param :location
      param :routeParams
      param :routes
      param :params

      define_state show_save: false
      define_state errors: []
      define_state show_modal: false
      define_state show_save: false

      before_mount do
        @mandate = ""
        @name = ""
        @leader_id = 0
        @tribe_id = 0
      end

      before_mount do
        state.squads! ReactiveRecord::Squad.all
        UIHelpers::UIHelper.clear_alert
      end

      def render
        div.container {
          if false #state.squads.nil? || state.squads.loading?
            br {}
            Shared::Spinner()
          else
            div.row {
              h2.text_info {
                i.fa.fa_th {}
                " Squads ".span
                small { Shared::Store.current_period[:name] } if Shared::Store.current_period
              }
              div.row {
                  div.panel.panel_default {
                    div.panel_body {
                      div.col_md_12 {
                        br
                        UIHelpers::AlertMessage()
                        modal_render
                        Bs.Button(bsStyle: :primary) { "New Squad" }.on(:click) do
                          reset_form
                          state.show_modal! true
                        end
                        table_render
                      }
                    }
                  }
              }
            }
          end
        }
      end

      def table_render
        div.row {
          div.col_md_12 {
            br {}
            table(class: "table table-hover") {
              thead {
                tr {
                  td.text_muted.small(width: '20%') { "SQUAD" }
                  td.text_muted.small(width: '20%') { "TRIBE" }
                  td.text_muted.small(width: '20%') { "LEADER" }
                  td.text_muted.small(width: '40%') { "MANDATE" }
                }
              }
              tbody {
                state.squads.each do |squad|
                  table_row squad
                end
              }
            }
          }
        }
      end

      def table_row squad
        tr {
            td(width: '20%') { span.link {
              squad.name }.on(:click) do
                set_form squad
                state.show_modal! true
              end
            }
            td(width: '20%') { squad.tribe.name }
            td(width: '20%') { squad.leader.full_name }
            td(width: '60%') { squad.mandate }
        }
      end

      def close
        state.show_modal! false
      end

      def reset_form
        @squad_id = 0
        @delete_disabled = true
        @name = ""
        @mandate = ""
        @leader_id = 0
        @tribe_id = 0
        state.show_save! false
        state.show_delete_confirm! false
        state.errors! []
        state.show_spinner! false
      end

      def set_form squad
        @squad_id = squad.id
        @delete_disabled = squad.can_delete? ? false : true
        @name = squad.name
        @mandate = squad.mandate
        @leader_id = squad.leader.id
        @tribe_id = squad.tribe.id
        state.show_delete_confirm! false
        state.errors! []
        state.show_spinner! false
      end

      def delete
        HTTP.delete("/api/v3/squad/#{@squad_id}.json") do |response|
          if response.ok?
            # Shared::Store.get_squads
            state.show_modal! false
            UIHelpers::UIHelper.set_alert @name, "has been deleted"
          else
            puts response
            alert "Unable to delete Squad"
          end
        end
      end

      def save
        data = {squad: {name: @name,
          mandate: @mandate, leader_id: @leader_id, tribe_id: @tribe_id}
        }
        if @squad_id == 0
          HTTP.post("/api/v3/squad.json", payload: data) do |response|
            if response.ok?
              state.show_modal! false
              UIHelpers::UIHelper.set_alert @name, "has been created"
            else
              alert "Unable to create Squad"
            end
          end
        else
          HTTP.patch("/api/v3/squad/#{@squad_id}.json", payload: data) do |response|
            if response.ok?
              # Shared::Store.get_squads
              state.show_modal! false
              UIHelpers::UIHelper.set_alert @name, "has been updated"
            else
              alert "Unable to update Squad"
            end
          end
        end
      end

      def save_modal
        state.errors! []
        name_validation
        mandate_validation
        leader_validation
        tribe_validation
        unless state.errors.any?
          state.show_spinner! true
          state.errors! []
          save
        end
      end

      def name_validation
        case
        when @name.length < 5
          state.errors! << "Name must be more than 5 chars"
        when @name.length > 30
          state.errors! << "Name must be less than 30 chars"
        end
      end

      def mandate_validation
        case
        when @mandate.length < 10
          state.errors! << "Mandate must be more than 10 chars"
        when @mandate.length > 100
          state.errors! << "Mandate must be less than 100 chars"
        end
      end

      def leader_validation
        case
        when @leader_id.to_i == 0 || !@leader_id
          state.errors! << "Please select a leader"
        end
      end

      def tribe_validation
        case
        when @tribe_id.to_i == 0 || !@tribe_id
          state.errors! << "Please select a Tribe"
        end
      end

      def modal_render
        Bs.Modal(show: state.show_modal, backdrop: 'static', onHide: lambda { close }) {
          Bs.ModalHeader {
            h4 { "Squad" }
          }
          Bs.ModalBody {
            Bs.FormGroup {
              Bs.ControlLabel { "* Tribe" }
              Bs.FormControl(componentClass: "select", placeholder: "select", defaultValue: @tribe_id) {
                option(value: 0) {"select"}
                ReactiveRecord::Tribe.all.each do |tribe|
                  option(value: tribe.id) { tribe.name }
                end
              }.on(:change) do |e|
                @tribe_id = e.target.value
              end
            }
            Bs.FormGroup {
              Bs.ControlLabel { "* Name" }
              Bs.FormControl.Feedback(defaultValue: @name ,type: :text, placeholder: "(5 - 30 chars)").on(:change) do |e|
                @name = e.target.value
              end
            }
            Bs.FormGroup {
              Bs.ControlLabel { "* Mandate" }
              Bs.FormControl(componentClass: :textarea, defaultValue: @mandate,
                placeholder: "What is the main purpose or mandate of this Squad? (5 - 200 chars)"
              ).on(:change) do |e|
                @mandate = e.target.value
              end
            }
            Bs.FormGroup {
              Bs.ControlLabel { "* Leader" }
              Bs.FormControl(componentClass: "select", placeholder: "select", defaultValue: @leader_id) {
                option(value: 0) {"select"}
                ReactiveRecord::Member.all.each do |member|
                  option(value: member.id) { member.full_name }
                end
              }.on(:change) do |e|
                @leader_id = e.target.value
              end
            }
            Bs.ModalFooter {
              span.pull_right {
                Bs.ButtonToolbar {
                  if !state.show_delete_confirm
                    if @squad_id != 0
                      Bs.Button(bsStyle: 'danger', class: 'danger-outline', disabled: @delete_disabled ? true : false) { 'Delete this Squad' }.on(:click) {
                        state.show_delete_confirm! true
                      }
                    end
                    Bs.Button(bsStyle: 'success') { 'Save' }.on(:click) { save_modal }
                  else
                    Bs.Button(bsStyle: :danger) { "Confirm Delete"}. on(:click) do
                      delete
                    end
                  end
                  Bs.Button { 'Cancel' }.on(:click) { close }
                }
              }
              if state.errors.any?
                br
                br
                div(class: "alert alert-danger") {
                  state.errors.each do |error|
                    para { "#{error}" }
                  end
                }
              end
              if state.show_spinner
                br
                br
                br
                Shared::SpinnerSpan()
                span { " working"}
              end
            }
          }
        }
      end
    end
  end
end

```